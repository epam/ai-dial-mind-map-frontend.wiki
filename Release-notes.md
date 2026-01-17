# 0.3.0

### Versions:
**mind-map-backend:** 0.12.10  
**mind-map-frontend:** 0.9.9

### Change log

- Lite generation mode
- .txt format support
- Multi-line input support
- Migration to Dial Core Routes flow
- Chat context
- Like/dislike in the chat
- Citations quality improvement
- Minor bug fixes, enhancements and security fixes

### Configuration changes

The migration guide [here](https://github.com/epam/dial-mind-map-frontend/wiki/Migration-Guide-from-0.2-to-0.3).

# 0.2.0

### Versions:
**mind-map-backend:** 0.11.6  
**mind-map-frontend:** 0.8.13

### Change log

- Added customization for chat UI/UX
- Supported playback
- Supported pasting multiple links
- Supported import/export
- Changed main model from deprecated `GPT-4o` to `GPT-4.1`
- Stability improvements/Minor UX fixes/Security fixes

### Configuration changes

#### Frontend
- Need to configure `THEMES_CONFIG` env if there are non-standard themes in the dial (standard themes: `light`, `dark`, `light-orange`)

#### DIAL Core
- Need to add `"dial:applicationTypePlaybackSupport": true` in `applicationTypeSchemas`.
- Need to change `dial:propertyKind` to `client` for the `mindmap_folder` property in `applicationTypeSchemas`.

# 0.1.0

### Versions:  
**mind-map-backend:** 0.10.3  
**mind-map-frontend:** 0.6.3
