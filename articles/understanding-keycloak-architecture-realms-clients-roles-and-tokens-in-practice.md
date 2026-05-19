# Understanding Keycloak Architecture: Realms, Clients, Roles, and Tokens in Practice

In the previous article, we focused on infrastructure: running a production-ready Keycloak instance with PostgreSQL using Docker Compose. That is a necessary first step, but it is only the foundation. Before wiring authentication into applications, you need to understand the internal model Keycloak uses to represent identity, applications, permissions, and tokens.

That is where many integrations go wrong.

Developers often get a Keycloak login screen working, receive a JWT, and move on without really understanding what a realm is, why a client exists, when to use realm roles versus client roles, or why certain claims appear in a token. The result is usually a system that works just enough for a demo, then becomes confusing when multiple applications, environments, or permission models enter the picture.

In this article, I will walk through the core Keycloak concepts using a small but realistic example:

- one Keycloak server
- one realm: `demo-realm`
- one backend API client
- one test user
- a minimal Spring Boot API with two endpoints:
  - `/public`
  - `/admin`

The goal is not to go deep into Spring Security yet. The Spring Boot API is just a thin resource server so we can see how Keycloak concepts behave in a real system.

---

## Scenario setup

Assume Keycloak is already running from the previous article and available at:

```text
http://localhost:8080
```

We will add a tiny Spring Boot API on:

```text
http://localhost:8081
```

At a high level, the architecture looks like this:

1. A user logs in against Keycloak.
2. Keycloak authenticates the user inside `demo-realm`.
3. Keycloak issues JWT tokens for a client that represents our backend API.
4. The Spring Boot API validates the access token and protects `/admin`.

> Diagram suggestion: Insert a simple architecture diagram here showing **User -> Keycloak -> Spring Boot API**, with `demo-realm` inside Keycloak and JWT validation happening in the API.

---

## Step 1: Create the realm

In the Keycloak admin console, create a realm named:

```text
demo-realm
```

### What a realm actually is

A realm is an isolated authentication domain. It contains its own:

- users
- groups
- roles
- clients
- identity provider configuration
- token settings

The easiest way to think about a realm is: **everything inside a realm belongs to the same security boundary**.

That isolation matters more than people expect. Users from one realm do not automatically exist in another. Roles are not shared across realms. Tokens issued by one realm are not equivalent to tokens from another realm.

In real projects, realms are commonly used to separate:

- internal employees vs external customers
- one SaaS tenant model from another
- development/test/demo environments
- completely different business domains

### A common misconception

One of the most frequent mistakes is using realms as if they were just folders or labels for applications. They are much heavier than that. Creating too many realms can make operations, administration, and federation harder. On the other hand, putting unrelated security domains into the same realm usually leads to role sprawl and accidental coupling.

Use a new realm when you need a real security boundary, not just another app registration.

> Diagram suggestion: Insert a realm isolation diagram here showing two separate realms with separate users, roles, and clients.

---

## Step 2: Create the client

Inside `demo-realm`, create a client for the backend API:

```text
Client ID: spring-api
```

For this article, configure it as a **confidential** client.

For the demo token request later in the article, also enable **Direct Access Grants** on this client. That is only to make it easy to obtain tokens with `curl` while we inspect the moving parts. It is not the flow I would recommend for a real browser-based application.

### What a client is

In Keycloak, a client represents an application or service that participates in authentication or authorization. That could be:

- a frontend SPA
- a backend API
- a mobile app
- a machine-to-machine service

The important point is that Keycloak does not issue tokens "for a user in general." It issues tokens in the context of a client.

That design is why client configuration affects:

- which flows are allowed
- whether a secret is required
- what roles may appear in the token
- what the token audience should be

### Public vs confidential clients

This distinction matters a lot.

#### Public client

A public client cannot safely keep a client secret. Typical examples:

- browser-based single-page applications
- mobile apps

Because the application runs on a user-controlled device, any embedded secret is effectively public.

#### Confidential client

A confidential client can securely keep credentials on the server side. Typical examples:

- backend applications
- server-rendered web apps
- machine-to-machine services

For our Spring Boot backend example, confidential is the correct choice because the API runs on the server and can safely use a secret if needed.

### Why developers often get this wrong

A very common mistake is registering a backend as a public client because "it is easier during setup." That usually works for a while, but it weakens the design and leads to confusion about flows, secrets, and token exchange later.

If the application runs on the server and can protect credentials, use a confidential client.

---

## Step 3: Create users

Create a test user in `demo-realm`:

```text
Username: alice
Password: changeit
```

Disable temporary password mode so the user can log in without an initial reset flow for this demo.

### What a user means in Keycloak

A user is the identity being authenticated. That sounds obvious, but in practice the important part is what Keycloak stores around that identity:

- credentials
- profile attributes
- role mappings
- group memberships
- required actions
- federated identity links

In production, users are often not created manually. They may come from LDAP, Active Directory, or an external identity provider. Even then, the same Keycloak concepts still apply: users exist within a realm and receive permissions through mappings.

---

## Step 4: Create roles

Now create two roles:

- realm role: `user`
- client role under `spring-api`: `admin`

Then assign both roles to `alice`.

### Roles are where your authorization model begins

Authentication answers: **Who is this user?**

Authorization answers: **What is this user allowed to do?**

Roles are one of the main ways Keycloak carries authorization data into tokens.

### Realm roles

Realm roles are global within a realm. They are not tied to a single application. Use them for broad, cross-application permissions such as:

- `employee`
- `support`
- `platform-admin`

In our example, `user` is a realm role because it represents a broad identity classification inside `demo-realm`.

### Client roles

Client roles belong to a specific client. They are useful when permissions only make sense for one application or service.

Examples:

- `invoice-reader` for an invoicing API
- `catalog-editor` for a product service
- `admin` for one specific backend

In our example, `admin` is a client role under `spring-api` because it is only meaningful to that API.

### Why role design matters

This is where real systems either stay maintainable or become painful.

If everything becomes a realm role, every application starts sharing a global permission namespace. That usually turns into a mess. Names become vague, teams hesitate to change anything, and tokens accumulate irrelevant permissions.

If everything becomes a client role, cross-cutting permissions become hard to reason about and duplicate role definitions start appearing across clients.

A practical rule:

- use **realm roles** for shared business or platform-level permissions
- use **client roles** for application-specific permissions

### Another common misconception

Many teams assume "roles in Keycloak" directly equal "authorities in Spring Security" with no design work required. That is rarely true in larger systems. Keycloak gives you a way to model and issue permissions, but you still need a deliberate authorization model.

> Diagram suggestion: Insert a relationship diagram here showing **realm -> clients -> users -> role mappings**, with realm roles and client roles clearly separated.

---

## Step 5: Log in and get tokens

For a simple walkthrough, use the password grant only as a demo tool to inspect the tokens quickly.

> In production, prefer standard browser-based flows such as Authorization Code with PKCE for user login. The password grant is not the model you should build new applications around.

Because this request uses `grant_type=password`, make sure **Direct Access Grants** is enabled for the `spring-api` client.

Request a token from Keycloak:

```bash
curl --request POST \
  --url http://localhost:8080/realms/demo-realm/protocol/openid-connect/token \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data 'client_id=spring-api' \
  --data 'client_secret=<client-secret>' \
  --data 'username=alice' \
  --data 'password=changeit' \
  --data 'grant_type=password'
```

You should receive a response like this:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 300,
  "refresh_expires_in": 1800,
  "refresh_token": "eyJhbGciOiJIUzI1NiJ9...",
  "token_type": "Bearer",
  "not-before-policy": 0,
  "session_state": "4bb1a7f0-87cb-4ea8-b9df-d12d52b5d8c2",
  "scope": "openid profile email"
}
```

At this point, the Keycloak concepts start becoming tangible.

---

## Token walkthrough

Keycloak returns at least two tokens in this flow:

- **access token**
- **refresh token**

They serve different purposes.

### Access token

The access token is what the API receives on each protected request:

```http
Authorization: Bearer <access-token>
```

This token is meant for resource access. It should be short-lived.

### Refresh token

The refresh token is used to obtain a new access token without forcing the user to authenticate again immediately.

This is another place where teams make bad assumptions. A refresh token is not just "another token." It is more sensitive than an access token in many architectures because it extends a session. Treat it accordingly.

> Diagram suggestion: Insert a request flow diagram here showing **login -> access token issued -> API call -> access token expiry -> refresh token used to get new access token**.

### Inspecting the access token

If you decode the JWT payload, it will look similar to this:

```json
{
  "exp": 1716148800,
  "iat": 1716148500,
  "jti": "2f6bafc1-55f0-4d39-aec5-f7d6f2a2e4da",
  "iss": "http://localhost:8080/realms/demo-realm",
  "aud": "account",
  "sub": "c8d9f0f1-1d84-4d10-bc0d-6a6d1b3fa123",
  "typ": "Bearer",
  "azp": "spring-api",
  "session_state": "4bb1a7f0-87cb-4ea8-b9df-d12d52b5d8c2",
  "preferred_username": "alice",
  "realm_access": {
    "roles": ["default-roles-demo-realm", "user"]
  },
  "resource_access": {
    "spring-api": {
      "roles": ["admin"]
    },
    "account": {
      "roles": ["manage-account", "view-profile"]
    }
  },
  "scope": "openid profile email"
}
```

The exact claims vary by configuration, but the important ones are consistent.

### `iss` - issuer

```json
"iss": "http://localhost:8080/realms/demo-realm"
```

The issuer identifies which realm issued the token. This is critical because the API uses the issuer to verify trust. If your Spring Boot app is configured with the wrong issuer URI, token validation will fail even if the token looks otherwise correct.

This is one of the first things I check when a Keycloak-backed resource server returns `401`.

### `aud` - audience

The audience tells you who the token is intended for. This is often misunderstood because Keycloak token content depends on client and mapper configuration.

Do not assume the audience will always match the client ID exactly without understanding how the token is being issued and consumed. In real systems, audience mistakes show up when one service tries to accept a token meant for something else.

Also remember that a default Spring Boot resource server setup validates signature, issuer, and expiration, but not necessarily audience unless you add that rule explicitly. Teams sometimes believe audience is being enforced when it is not.

### `sub` - subject

```json
"sub": "c8d9f0f1-1d84-4d10-bc0d-6a6d1b3fa123"
```

The subject is the stable identifier for the authenticated user inside the realm. It is not the username. That distinction matters because usernames can change, while subject identifiers are meant to remain stable.

If your application needs a durable user key, prefer `sub` over `preferred_username`.

### `exp` - expiration

```json
"exp": 1716148800
```

This is when the access token expires. APIs should reject expired access tokens and should not rely on the client to tell them whether the token is still valid.

Short-lived access tokens are a feature, not an inconvenience.

### Why roles appear inside the JWT

The role claims are typically split like this:

```json
"realm_access": {
  "roles": ["user"]
}
```

and:

```json
"resource_access": {
  "spring-api": {
    "roles": ["admin"]
  }
}
```

This is how Keycloak makes authorization data available to downstream services without requiring the API to call Keycloak on every request.

That does not mean you should cram all authorization logic into tokens. It means tokens can carry enough context for APIs to make local authorization decisions efficiently.

> Diagram suggestion: Insert a JWT structure diagram here showing **header / payload / signature**, with `iss`, `sub`, `exp`, `realm_access`, and `resource_access` highlighted.

---

## Minimal Spring Boot validation

Now let’s connect the token to a minimal Spring Boot API. The goal here is intentionally small:

- `/public` should be open
- `/admin` should require a valid JWT with the `admin` role

### Dependencies

For Maven, the only dependencies we need for this demo are:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>
</dependencies>
```

That is enough for the application to validate JWTs issued by Keycloak.

### `application.yml`

```yaml
server:
  port: 8081

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/demo-realm
```

The `issuer-uri` is the key configuration value. Spring Boot uses it to discover the realm metadata and signing keys.

### Minimal controller

```java
@RestController
public class DemoController {

    @GetMapping("/public")
    public String publicEndpoint() {
        return "public";
    }

    @GetMapping("/admin")
    public String adminEndpoint() {
        return "admin";
    }
}
```

### Minimal security configuration

By default, Spring Security will validate the JWT, but Keycloak role claims do not automatically become the exact authorities you usually want to check in code. For this lightweight demo, map the `spring-api` client role `admin` to a Spring authority.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .requestMatchers("/admin").hasRole("admin")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter()))
            )
            .build();
    }

    @Bean
    Converter<Jwt, ? extends AbstractAuthenticationToken> jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter scopesConverter = new JwtGrantedAuthoritiesConverter();
        scopesConverter.setAuthorityPrefix("SCOPE_");

        return jwt -> {
            Collection<GrantedAuthority> authorities = new ArrayList<>(scopesConverter.convert(jwt));

            Map<String, Object> resourceAccess = jwt.getClaim("resource_access");
            if (resourceAccess != null && resourceAccess.containsKey("spring-api")) {
                Map<String, Object> client = (Map<String, Object>) resourceAccess.get("spring-api");
                Collection<String> roles = (Collection<String>) client.get("roles");
                if (roles != null) {
                    roles.stream()
                        .map(role -> new SimpleGrantedAuthority("ROLE_" + role))
                        .forEach(authorities::add);
                }
            }

            return new JwtAuthenticationToken(jwt, authorities);
        };
    }
}
```

This is intentionally lightweight, but it demonstrates an important point: **the API is validating a Keycloak-issued JWT locally** and using the role information in the token to protect `/admin`.

### Test the endpoints

Call the open endpoint:

```bash
curl http://localhost:8081/public
```

Expected response:

```text
public
```

Now call the protected endpoint without a token:

```bash
curl -i http://localhost:8081/admin
```

Expected result:

```text
HTTP/1.1 401 Unauthorized
```

Then call it with the access token:

```bash
curl -H "Authorization: Bearer <access-token>" http://localhost:8081/admin
```

Expected response:

```text
admin
```

That is the end-to-end picture:

- Keycloak authenticates the user
- Keycloak issues the JWT
- Spring Boot validates the JWT signature and issuer
- Spring Boot reads the role claim
- `/admin` is allowed only when the expected role is present

> Diagram suggestion: Insert an authentication flow diagram here showing the request path for `/admin`, including token issuance, token validation, and authorization decision.

---

## Common mistakes

These are the issues I see most often when teams start using Keycloak with Spring Boot.

### 1. Choosing the wrong client type

If you register a server-side application as a public client, the configuration may appear to work at first, but the model is wrong. Server-side applications should generally be confidential clients because they can hold credentials safely.

### 2. Confusing realm roles with client roles

This causes a lot of unnecessary complexity. Realm roles are global to the realm. Client roles are scoped to one client. If you do not keep that distinction clear, your tokens become harder to interpret and your permission model becomes inconsistent.

### 3. Missing roles in the token

A role existing in Keycloak does not guarantee it will appear where your application expects it. Check:

- was the role assigned to the user?
- is it a realm role or a client role?
- is your application reading `realm_access` or `resource_access` correctly?

In practice, this is often treated as a Spring Security bug when it is actually a role-mapping misunderstanding.

### 4. Wrong `issuer-uri`

If the issuer in the token is:

```text
http://localhost:8080/realms/demo-realm
```

but the application is configured with something else, validation will fail. Small differences matter here, including the realm path.

### 5. Assuming the access token is enough for everything

Access tokens are for calling APIs. Refresh tokens are for renewing sessions. ID tokens serve a different purpose in OpenID Connect. Mixing these concepts leads to flawed client behavior and weak security decisions.

When troubleshooting authentication problems, the first question should often be: **which token are we actually talking about?**

---

## Final thoughts

Before you integrate Keycloak deeply into a Spring application, it is worth getting these concepts straight:

- realms define the security boundary
- clients represent applications and services
- users are authenticated identities inside a realm
- roles model permissions
- tokens carry authentication and authorization context between systems

Once those pieces are clear, the Spring Boot side becomes much easier to reason about. You stop treating Keycloak as a black box and start understanding why the token looks the way it does, why a role is missing, or why a resource server rejects a request.

That foundation is what you need before moving to the next step: a more production-style Spring Security integration with better authority mapping, environment-aware configuration, and cleaner authorization design.
