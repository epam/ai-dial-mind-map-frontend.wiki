



A quick set of steps to deploy Mind Map Studio. The latest stable is `registry-dev.deltixhub.com/ai/dial/application/mind-map-frontend:0.8.13`.

---

## 1. Configure Auth Provider

Currently only **Keycloak** is supported. Other DIAL-compatible providers can be supported by request.

`https://mind-map-ui.io` should be replaced with the actual url of the Mind Map Studio. `secret` and `client.secret.creation.time` must be changed.

```yaml
# example: keycloak.yaml
  - clientId: mind-map-ui
    name: mind-map-ui
    description: Mind Map Studio client
    rootUrl: https://mind-map-ui.io
    adminUrl: https://mind-map-ui.io
    baseUrl: https://mind-map-ui.io
    surrogateAuthRequired: false
    enabled: true
    clientAuthenticatorType: client-secret
    secret: <please set secret>
    redirectUris:
      - https://mind-map-ui.io/*
    webOrigins:
      - https://mind-map-ui.io
    notBefore: 0
    bearerOnly: false
    consentRequired: false
    standardFlowEnabled: true
    implicitFlowEnabled: false
    directAccessGrantsEnabled: true
    serviceAccountsEnabled: false
    publicClient: false
    frontchannelLogout: true
    protocol: openid-connect
    attributes:
      oidc.ciba.grant.enabled: "false"
      client.secret.creation.time: <please set creation time>
      backchannel.logout.session.required: "true"
      display.on.consent.screen: "false"
      oauth2.device.authorization.grant.enabled: "false"
      backchannel.logout.revoke.offline.tokens: "false"
    authenticationFlowBindingOverrides: {}
    fullScopeAllowed: true
    nodeReRegistrationTimeout: -1
    defaultClientScopes:
      # WORKAROUND: adding `basic` scope as recommended workaround by keycloak-config-cli developers
      # ref: https://github.com/adorsys/keycloak-config-cli/blob/v6.4.0/docs/FEATURES.md#keycloak-version-2501
      - "basic"
      - web-origins
      - acr
      - profile
      - roles
      - email
      - dial
    optionalClientScopes:
      - address
      - phone
      - offline_access
      - microprofile-jwt
```

## 2. Update DIAL Chat Configuration

Allow your Mind Map Studio URL in the DIAL chat by setting these variables to the URL where the Mind Map Studio will be hosted:

```env
ALLOWED_IFRAME_ORIGINS='https://mind-map-ui.io'
ALLOWED_IFRAME_SOURCES='https://mind-map-ui.io'
```

## 3. Add Mind Map Studio schema to the DIAL

`http://mind-map-backend.io` must be changed to the actual backend url.

```json
{
    "applicationTypeSchemas": [
        {
            "$schema": "https://dial.epam.com/application_type_schemas/schema#",
            "$id": "http://dev-dial-core.io/custom_application_schemas/mind-map-apps",
            "dial:applicationTypeEditorUrl": "https://mind-map-ui.io/sources",
            "dial:applicationTypeViewerUrl": "https://mind-map-ui.io/chat",
            "dial:applicationTypeDisplayName": "Mind map",
            "dial:applicationTypeCompletionEndpoint": "http://mind-map-backend.io/openai/deployments/mindmap/chat/completions",
            "dial:applicationTypeIconUrl": "Mind-Map.svg",
            "dial:applicationTypePlaybackSupport": true,
            "dial:applicationTypeBucketCopy": "ENABLED",
            "dial:applicationTypeRoutes": {
                "restricted_gets": {
                    "dial:rewritePath": true,
                    "dial:paths": [
                        "/v1/appearances/export",
                        "/v1/history",
                        "/v1/sources",
                        "/v1/sources/export"
                    ],
                    "dial:methods": [
                        "GET"
                    ],
                    "dial:upstreams": [
                        {
                            "dial:endpoint": "http://mind-map-backend.io"
                        }
                    ],
                    "dial:order": 1,
                    "dial:permissions": [
                        "WRITE",
                        "READ"
                    ]
                },
                "read": {
                    "dial:rewritePath": true,
                    "dial:paths": [
                        "/v1/.*"
                    ],
                    "dial:methods": [
                        "GET"
                    ],
                    "dial:upstreams": [
                        {
                            "dial:endpoint": "http://mind-map-backend.io"
                        }
                    ],
                    "dial:order": 2,
                    "dial:permissions": [
                        "READ"
                    ]
                },
                "write": {
                    "dial:rewritePath": true,
                    "dial:paths": [
                        "/v1/.*"
                    ],
                    "dial:methods": [
                        "DELETE",
                        "POST",
                        "PUT",
                        "PATCH"
                    ],
                    "dial:upstreams": [
                        {
                            "dial:endpoint": "http://mind-map-backend.io"
                        }
                    ],
                    "dial:order": 3,
                    "dial:permissions": [
                        "WRITE",
                        "READ"
                    ]
                }
            },
            "$defs": {},
            "properties": {
                "mindmap_folder": {
                    "type": "string",
                    "format": "dial-file-encoded",
                    "dial:file": true,
                    "dial:meta": {
                        "dial:propertyKind": "client",
                        "dial:propertyOrder": 1
                    }
                }
            },
            "required": []
        }
    ]
}
```

## 4. Set Environment Variables
Finally, fill in all required environment variables as specified in the [README.md](https://gitlab.deltixhub.com/Deltix/openai-apps/mindmap/-/blob/development/README.md?ref_type=heads). Example:
```env
NEXTAUTH_SECRET=secret                           # Secret key for NextAuth.js auth
NEXTAUTH_URL=https://mind-map-ui.io              # Base URL for auth callbacks

AUTH_KEYCLOAK_CLIENT_ID=mind-map-client          # Keycloak client ID
AUTH_KEYCLOAK_SECRET=<actual secret>             # Keycloak client secret
AUTH_KEYCLOAK_HOST=https://auth.example.com      # Keycloak server URL
AUTH_KEYCLOAK_REALM=myrealm                      # Keycloak realm name

THEMES_CONFIG_HOST=https://themes.example.com    # Custom themes host

DIAL_API_HOST=https://dial-api.example.com       # AI DIAL API host
DIAL_CHAT_HOST=https://dial-chat.example.com     # AI DIAL chat host

MINDMAP_IFRAME_TITLE="Mind map"                  # Must match `dial:applicationTypeDisplayName` in the DIAL app schema
AUTH_UI_MODE=popup                               # Controls the authentication UI mode: popup, tab, or sameWindow (defaults to popup)
```

## 5. Backend configuration

The latest stable is `registry-dev.deltixhub.com/ai/dial/application/mind-map-backend:0.11.6`.

| Variable                    | Default | Description                                                                                                                               |
| --------------------------- | :------: | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `DIAL_URL`           | Required to set | URL of the core DIAL server                                                       |
| `RAG_MODEL`              | gpt-4o-2024-05-13 | The deployment model name for the rag part.                                                                            |
| `GENERATOR_MODEL`              | gpt-4.1-2025-04-14 | The deployment model name for the graph generator part                                                                            |
| `DESCRIPTION_INDEX_DEPLOYMENT_NAME`              | gpt-4o-mini-2024-07-18 | The deployment model name to generate descriptions for the images from the sources.                                                                            |
