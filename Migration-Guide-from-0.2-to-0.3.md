1. Upgrade **Mind Map Frontend** to `mind-map-frontend:0.9.5`
2. Upgrade **Mind Map Backend** to `mind-map-backend:0.12.2`
3. Need to add `dial:applicationTypeBucketCopy` and `dial:applicationTypeRoutes` to the `applicationTypeSchemas` section of the **DIAL Core config**: (`http://mind-map-backend.io` **must be changed** to the actual backend url)

```json
{
    "dial:applicationTypeDisplayName": "Mind map",

    ↓↓↓ New parameters ↓↓↓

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
    }
}
```
