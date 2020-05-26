Welcome to the sjz wiki!

## Functional Services
<img width="660" alt="Architecture" src="https://github.com/vincent-scw/sjz/blob/master/doc/architecture.png" />

## Infrastructure Services

#### [Auth Service](https://github.com/vincent-scw/sjz/wiki/Auth-Service)
The project leverages [IdentityServer4](https://github.com/IdentityServer/IdentityServer4) and provides OAuth2 and OpenID authentication.
To make life simple, I only allow External login (Github & Linkedin). I use [`Authorization Code with PKCE`](https://tools.ietf.org/html/rfc6749#section-1.3.1) grant type for users authorization,
and [`Client Credentials`](https://tools.ietf.org/html/rfc6749#section-4.4) grant for microservices authorization.
