# Task 1 — Codebase Understanding

> Read-only analysis of `spring-boot-realworld-example-app`.
> Every claim is grounded in the cited source. Conclusions are split into **Verified**
> (read directly in source) and **Assumption / Inference** (reasoned from the code, not
> explicitly enforced).

## 1. High-level architecture

**Verified.** A Spring Boot 2.6 + MyBatis application (Java 11) that follows
DDD-flavored layering and exposes the *same* domain through **two adapters**:
REST (Spring MVC) and GraphQL (Netflix DGS).

- Build / dependencies: `build.gradle` — `spring-boot-starter-web`, `-security`,
  `-validation`, `-hateoas`, `mybatis-spring-boot-starter`,
  `graphql-dgs-spring-boot-starter`, `flyway-core`, `jjwt`, `joda-time`, `sqlite-jdbc`.
- Entry point: `src/main/java/io/spring/RealWorldApplication.java`.

Four source layers under `io.spring` (see README "How it works"):

| Layer            | Responsibility                                                |
|------------------|--------------------------------------------------------------|
| `api`            | Web / MVC controllers + security + exception handling        |
| `core`           | Domain entities, repository **interfaces**, domain services  |
| `application`    | Query services + DTOs + command params (CQRS read side)      |
| `infrastructure` | MyBatis mappers + repository **implementations**             |

A separate `graphql` package holds the DGS data fetchers / mutations.

The design uses **CQRS**: writes flow through `core` domain entities + `*CommandService`;
reads flow through `application` query services backed by
`infrastructure.mybatis.readservice` (see §5–6).

## 2. Package responsibilities

**Verified:**

- **`api`** — Spring MVC `@RestController`s, one per resource:
  `api/ArticlesApi.java`, `api/ArticleApi.java`, `api/UsersApi.java`,
  `api/CommentsApi.java`, `api/ProfileApi.java`, `api/TagsApi.java`,
  `api/CurrentUserApi.java`, `api/ArticleFavoriteApi.java`.
  Subpackages: `api/security` (`WebSecurityConfig`, `JwtTokenFilter`) and
  `api/exception` (`CustomizeExceptionHandler`, error resources, and domain
  exceptions such as `ResourceNotFoundException`, `NoAuthorizationException`,
  `InvalidRequestException`, `InvalidAuthenticationException`).
- **`core`** — Pure domain, no Spring-web dependencies. Entities `Article`, `User`,
  `Comment`, `Tag`, `ArticleFavorite`, `FollowRelation`; repository interfaces
  (`ArticleRepository`, `UserRepository`, `CommentRepository`,
  `ArticleFavoriteRepository`); domain services `AuthorizationService` (ownership
  checks) and `JwtService` (interface). See
  `core/article/Article.java`, `core/service/AuthorizationService.java`.
- **`application`** — Read-model / query side + input params + DTOs. Query services
  (`ArticleQueryService`, `UserQueryService`, `ProfileQueryService`,
  `CommentQueryService`, `TagsQueryService`); `application/data/*` DTOs
  (`ArticleData`, `UserData`, `ProfileData`, `CommentData`, `UserWithToken`);
  command-param objects with Bean Validation (`article/NewArticleParam`,
  `user/RegisterParam`, custom validators such as `DuplicatedArticleValidator`);
  write orchestration (`article/ArticleCommandService`, `user/UserService`);
  cursor / offset pagination helpers (`CursorPager`, `CursorPageParameter`, `Page`).
- **`infrastructure`** — Technical implementations:
  `repository/MyBatis*Repository` implement the `core` interfaces;
  `mybatis/mapper/*` (write mappers) and `mybatis/readservice/*` (read mappers) are
  MyBatis `@Mapper` interfaces backed by `resources/mapper/*.xml`;
  `infrastructure/service/DefaultJwtService` implements `core.JwtService`;
  `infrastructure/mybatis/DateTimeHandler` is a custom type handler for Joda
  `DateTime`. See `infrastructure/repository/MyBatisArticleRepository.java`.

**Inference:** `core` depends on nothing outward; `infrastructure` and `api` depend
inward on `core` / `application` — the classic dependency-inversion arrangement
(interface in `core`, implementation in `infrastructure`). Confirmed via imports, not
by an enforced module boundary: this is a single Gradle module, so the boundary is
conventional, not compiler-enforced.

## 3. Request flow — creating an article (REST `POST /articles`)

**Verified**, tracing the call chain:

1. `JwtTokenFilter` runs first, authenticates the bearer token and populates the
   `SecurityContext` (see §4). — `api/security/JwtTokenFilter.java`
2. `ArticlesApi.createArticle(@Valid @RequestBody NewArticleParam, @AuthenticationPrincipal User user)`.
   `@Valid` triggers Bean Validation on `NewArticleParam`. — `api/ArticlesApi.java:27-40`
3. Validation: `title` / `description` / `body` are `@NotBlank`, plus
   `@DuplicatedArticleConstraint` on `title` → `DuplicatedArticleValidator.isValid`
   calls `articleQueryService.findBySlug(Article.toSlug(title), null)` to reject
   duplicate slugs. — `application/article/NewArticleParam.java`,
   `application/article/DuplicatedArticleValidator.java`
4. `ArticleCommandService.createArticle(param, creator)` builds a `core.Article`
   and calls `articleRepository.save`. — `application/article/ArticleCommandService.java:18-29`
5. The `Article` constructor generates a `UUID` id, derives `slug` via `toSlug`,
   maps `tagList` → `Tag` set, and sets timestamps. — `core/article/Article.java:33-49`
6. `MyBatisArticleRepository.save` (`@Transactional`): if `findById` returns null →
   `createNew` (upsert tags via `findTag` / `insertTag`, insert `article_tags`
   relations, then insert the article). — `infrastructure/repository/MyBatisArticleRepository.java:20-42`;
   SQL in `resources/mapper/ArticleMapper.xml`
7. The controller re-reads through the **read side**:
   `articleQueryService.findById(article.getId(), user)` returns an `ArticleData`
   DTO (joins author profile, fills `favorited` / `favoritesCount` / `following`),
   wrapped as `{"article": ...}` with HTTP 200. — `application/ArticleQueryService.java:187-197`

**Note (verified):** Authorization is *not* checked on create — any authenticated
user may create an article. Ownership checks apply only to update / delete (§4).

**GraphQL equivalent (verified):** `graphql/ArticleMutation.createArticle` performs
the same steps, but resolves the user via `SecurityUtil.getCurrentUser()` and returns
a DGS payload carrying the domain `Article` as `localContext` (see §5).

## 4. Authentication & authorization

**Verified — Authentication:**

- Stateless JWT. `WebSecurityConfig` sets `SessionCreationPolicy.STATELESS`,
  disables CSRF, enables CORS, registers `JwtTokenFilter` *before*
  `UsernamePasswordAuthenticationFilter`, and uses an entry point returning 401. —
  `api/security/WebSecurityConfig.java:36-72`
- `JwtTokenFilter` reads `Authorization: Token/Bearer <jwt>` (takes `split[1]`),
  validates via `jwtService.getSubFromToken`, loads the `User` via
  `userRepository.findById`, and sets a `UsernamePasswordAuthenticationToken` with
  **empty authorities**. — `api/security/JwtTokenFilter.java`
- Tokens are minted by `DefaultJwtService` (HS512; `jwt.secret` / `jwt.sessionTime`
  from `application.properties`; subject = user id). —
  `infrastructure/service/DefaultJwtService.java:211-234`
- Login / registration issue tokens in `UsersApi` (`POST /users`, `POST /users/login`);
  password verification uses `BCryptPasswordEncoder`. — `api/UsersApi.java:48-60`

**Verified — Authorization (two tiers):**

- **Route-level** in `WebSecurityConfig`: public = `POST /users`, `POST /users/login`,
  `GET /articles/**`, `GET /profiles/**`, `GET /tags`, `/graphql`, `/graphiql`,
  `OPTIONS`; `GET /articles/feed` and everything else require authentication.
- **Resource / ownership-level** in `core.service.AuthorizationService`:
  `canWriteArticle` = `user.id == article.userId`; `canWriteComment` = article owner
  OR comment author. Enforced explicitly in `ArticleApi.updateArticle` /
  `deleteArticle` (throwing `NoAuthorizationException`) and mirrored in
  `ArticleMutation`. — `api/ArticleApi.java:44-80`

**Inference:** No Spring `GrantedAuthority` / role model is used (the authorities list
is always empty) — authorization is entirely path rules + manual ownership checks,
not role-based.

## 5. How REST and GraphQL share business logic

**Verified.** Both adapters call the *same* `application` / `core` services; no
business logic lives in controllers or fetchers:

- Create article: REST `ArticlesApi.createArticle` and GraphQL
  `ArticleMutation.createArticle` both build `NewArticleParam` and call
  `articleCommandService.createArticle(param, user)`. — `graphql/ArticleMutation.java:34-52`
- Update / delete: both call `articleCommandService.updateArticle` /
  `articleRepository.remove` after the same `AuthorizationService.canWriteArticle` check.
- Reads: both go through `ArticleQueryService`.
- The only adapter-specific difference is **how the current user is obtained**: REST
  uses `@AuthenticationPrincipal User`; GraphQL uses `SecurityUtil.getCurrentUser()`,
  which reads the same `SecurityContextHolder`. — `graphql/SecurityUtil.java`
- DGS fetchers pass domain objects / DTOs down via `DataFetcherResult.localContext`,
  and child resolvers (e.g. `ArticleDatafetcher.getArticle`) read
  `dfe.getLocalContext()` to assemble the typed GraphQL payload. —
  `graphql/ArticleDatafetcher.java:300-320`

This matches the README claim: "REST or GraphQL is just a kind of adapter; the domain
layer is consistent." Schema lives at `resources/schema/schema.graphqls`; DGS
generates `io.spring.graphql.types.*` and `DgsConstants` at build time (see the
`com.netflix.dgs.codegen` plugin in `build.gradle`).

## 6. Persistence

**Verified.** MyBatis Data-Mapper pattern over **SQLite** (`jdbc:sqlite:dev.db`), with
schema managed by **Flyway** (`resources/db/migration/V1__create_tables.sql`: tables
`users`, `articles`, `article_favorites`, `follows`, `tags`, `article_tags`,
`comments`). Configuration in `application.properties`
(`map-underscore-to-camel-case`, `mapper-locations=mapper/*.xml`, custom
`DateTimeHandler` type handler). `@EnableTransactionManagement` via `MyBatisConfig`.

Two distinct mapper families (the CQRS split):

- **Write** (`infrastructure/mybatis/mapper`, e.g. `ArticleMapper`): CRUD on domain
  entities; used by `MyBatis*Repository` implementations. `save` performs a manual
  upsert (insert vs. update) and maintains tag relations. SQL includes conditional
  `<set>` / `<if>` updates in `ArticleMapper.xml`.
- **Read** (`infrastructure/mybatis/readservice`, e.g. `ArticleReadService`): returns
  `application/data` DTOs directly via join queries (author profile, tags), supporting
  both offset (`Page`) and cursor (`CursorPageParameter`) pagination. SQL in
  `ArticleReadService.xml`, with shared result maps in `TransferData.xml`.

Repository interfaces live in `core`, implementations in `infrastructure`
(dependency inversion). `save` is `@Transactional`. — `infrastructure/mybatis/mapper/ArticleMapper.java`

## 7. Test organization

**Verified.** JUnit 5; tests are layered to mirror the production packages under
`src/test/java/io/spring`. Three main styles:

- **Web / API slice tests** (`io.spring.api.*`): `@WebMvcTest(<Controller>.class)` +
  `@Import({WebSecurityConfig, JacksonCustomizations})`, driven by **RestAssured
  MockMvc**; collaborators are mocked with `@MockBean`. A shared base
  `TestWithCurrentUser` builds a fixture user plus mocked repositories / JWT. E.g.
  `ArticlesApiTest`, `ListArticleApiTest`, `UsersApiTest`, `CommentsApiTest`,
  `CurrentUserApiTest`. — `test/.../api/TestWithCurrentUser.java`
- **Repository / persistence tests** (`io.spring.infrastructure.*`): extend
  `DbTestBase` (`@MybatisTest` + `@AutoConfigureTestDatabase(Replace.NONE)` +
  `@ActiveProfiles("test")`), `@Import`ing the specific MyBatis repo(s) — real SQLite
  and real SQL. E.g. `MyBatisArticleRepositoryTest`, `MyBatisUserRepositoryTest`,
  `MyBatisCommentRepositoryTest`, `MyBatisArticleFavoriteRepositoryTest`. One
  full-context `@SpringBootTest` (`ArticleRepositoryTransactionTest`) verifies
  transactional rollback. — `test/.../infrastructure/DbTestBase.java`
- **Query-service tests** (`io.spring.application.*`): also extend `DbTestBase` and
  `@Import` the query service plus needed repos to exercise read-side joins end-to-end
  against the DB. E.g. `ArticleQueryServiceTest`, `CommentQueryServiceTest`,
  `ProfileQueryServiceTest`, `TagsQueryServiceTest`.
- **Pure unit tests**: `core/article/ArticleTest` (slug logic, no Spring) and
  `infrastructure/service/DefaultJwtServiceTest`.
- **Smoke test**: `RealworldApplicationTests.contextLoads` (`@SpringBootTest`).

Run with `./gradlew test`.

**Note:** No dedicated GraphQL-layer (resolver) tests were found; the `graphql`
package appears to be covered only indirectly through the shared services exercised by
the API / application tests. Treat "GraphQL is untested at the resolver level" as an
**inference** from the file listing, not a guarantee.
