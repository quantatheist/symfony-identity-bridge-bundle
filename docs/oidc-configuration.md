# Native Symfony 8.2 OIDC configuration

Use the [security example](../examples/symfony-8.2-native-security.yaml) and
[ENV example](../examples/.env.oidc.example). Configure the exact issuer,
including its trailing slash if present, independently from the full URL of
the discovery document. For OIDC discovery with a path in the issuer,
the standard derived location appends /.well-known/openid-configuration.
OAuth authorization server metadata uses a distinct discovery convention.

Symfony handles the web authorization code exchange, PKCE, state, nonce, ID
token validation, UserInfo subject validation and native logout. The web
option discovery_uri accepts a complete URL. The bearer handler's discovery
base_uri resolves a relative path and expects a base URL. Use a narrowly
scoped adapter when configuring a complete URL with that bearer API.

Identity Bridge consumes verified identities, maps exact groups, and supports
provider-independent identity resolution and managed role synchronization.
Applications own identity persistence, account state, provisioning and
household authorization. Never resolve an identity by matching an email address
or a display name. Keep the configured issuer and verified subject as the key.

The OAuth Resource Server Bundle supplies consumer and token profile policy.
JWT signature, issuer and audience validation use Symfony. Authentik access
tokens require the verified purpose marker, scope, authorized party and
bounded lifetime prescribed by the actual token profile. Enable public
consumers after real token-profile approval. Mobile and Home Assistant use
separate public clients with Authorization Code and PKCE S256, without client
secrets. Keep discovery and JWKS HTTPS and preserve each application's
endpoint trust constraints.

Registration uses Web with UserInfo. Teatime uses Web with ID token and a
separate Mobile consumer. Nailpolishment uses Web with ID token, Mobile and
Home Assistant. The groups claim must be emitted by a mapping of a requested
scope into the selected data source. Authentik is one provider example.

[Symfony web OIDC](https://symfony.com/doc/8.2/security/oidc_login.html)
[Symfony bearer authentication](https://symfony.com/doc/8.2/security/access_token.html)
