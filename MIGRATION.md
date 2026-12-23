# Migrating from 1.0.0 to Spring Security

For a Spring MVC API accepting JWT access tokens, Spring Security can authenticate
the request before the controller runs. You can keep the `@Identity` spelling
with an application-owned annotation.

## Decide which routes require authentication

In 1.0.0, removing an `@Identity` parameter also removes this starter's token
check for that method. Inventory protected and public routes before switching.
With Spring Security, the filter chain controls access independently of the
controller signature.

Boot's default resource server configuration requires authentication on every
route. If you have a `SecurityFilterChain`, enable JWT resource server support
in the chain that handles the API and review its authorization rules. Explicitly
permit public routes and require authentication for protected routes. A public
route in the same chain can still reject an invalid bearer token.

## Replace the dependency and configuration

Remove `io.hndrs:jwt-auth-spring-boot-starter`. Keep your MVC dependency or add
it explicitly if the old starter supplied it. With Spring Boot 4 dependency
management, add the [resource server starter](https://docs.spring.io/spring-boot/reference/using/build-systems.html).

```kotlin
implementation("org.springframework.boot:spring-boot-starter-security-oauth2-resource-server")
```

Replace `hndrs.jwt.key-store-path` with the following
[Boot properties](https://docs.spring.io/spring-boot/reference/security/oauth2.html).
Use the exact issuer from your provider and the audience assigned to your API.
Only the JWKS URL comes from the old setting.

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://issuer.example.com/
spring.security.oauth2.resourceserver.jwt.audiences[0]=https://api.example.com
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=https://issuer.example.com/.well-known/jwks.json
```

If your provider supports discovery, you can omit `jwk-set-uri`. Keep the issuer
and audience checks. Tokens accepted by the old configuration may fail these checks.

## Update controllers

With the default JWT principal, use `@AuthenticationPrincipal jwt: Jwt` to access
the token's typed claim getters. For existing claim maps, replace the old
`io.hndrs.jwt.Identity` import with this local [composed annotation](https://docs.spring.io/spring-security/reference/servlet/integrations/mvc.html).

```kotlin
import org.springframework.security.core.annotation.AuthenticationPrincipal

@Target(AnnotationTarget.VALUE_PARAMETER)
@Retention(AnnotationRetention.RUNTIME)
@AuthenticationPrincipal(expression = "claims")
annotation class Identity
```

For a typed `ClaimSetTransformer`, move the mapping into an application bean.
For example, to keep `@Identity user: CustomUser`, use the following **instead**
of the map annotation above. This example assumes the provider guarantees a
subject. If your application requires particular claims, validate them during
authentication so missing values fail before controller invocation.

```kotlin
import org.springframework.security.core.annotation.AuthenticationPrincipal
import org.springframework.security.oauth2.jwt.Jwt
import org.springframework.stereotype.Component

data class CustomUser(val id: String)

@Component("identityMapper")
class IdentityMapper {
    fun from(jwt: Jwt) = CustomUser(requireNotNull(jwt.subject))
}

@Target(AnnotationTarget.VALUE_PARAMETER)
@Retention(AnnotationRetention.RUNTIME)
@AuthenticationPrincipal(expression = "@identityMapper.from(#this)")
annotation class Identity
```

Review casts in existing mappers. For example, Spring's `Jwt.expiresAt` uses
`Instant`. If authorization rules also need the typed principal, consider
[customizing the authentication converter](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
so the mapping happens during authentication.

## Check custom behavior before rollout

- The default header remains `Authorization: Bearer <token>`. Replace a custom
  `RequestTokenResolver` with a [bearer token resolver](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/bearer-tokens.html).
  Changing the header name alone does not handle a custom `Token` prefix.
- Check clients that depend on the old `UnauthorizedIdentityException` response.
  Authentication failures now go through Spring Security's authentication entry point.
- Exercise the actual filter chain and decoder with signed test tokens. Verify
  valid identity mapping and 401 responses for missing, expired, incorrectly
  signed, wrong-issuer and wrong-audience tokens on protected routes. Check
  public access without credentials and 403 responses for insufficient authority
  where required. Mock principals alone skip token verification.
