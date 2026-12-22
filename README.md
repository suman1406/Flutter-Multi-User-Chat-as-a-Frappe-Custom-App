# Frappe Chat

A multi-user direct-messaging prototype with a Flutter client and a Frappe custom application backend.

## Implemented workflows

- Frappe token-based authentication and user signup/login.
- Direct chat creation/discovery, participant validation, persistent messages and read status.
- Adaptive polling for message refresh and route-level rate limiting.
- Flutter screens for authentication, chat listing, starting a conversation and messaging.

## Code map

| Path | Responsibility |
| --- | --- |
| `frappe_chat/frappe_chat/api.py` | Frappe endpoints and chat/user operations |
| `frappe_chat/frappe_chat/chat/doctype/` | Chat, message and participant DocTypes |
| `frappe_chat/frappe_chat/rate_limiter.py` | Rate-limit logic |
| `flutter_chat/lib/services/` | Flutter authentication, HTTP chat and polling logic |
| `flutter_chat/lib/screens/` | Client UI |
| `docs/` | Architecture and setup guides |

## Local development

Use the provided Docker Compose configuration and the setup guide to prepare a dedicated development Frappe site.

```bash
docker compose up -d
cd flutter_chat
flutter pub get
flutter run
```

Configure the Flutter API endpoint in `flutter_chat/lib/config/app_config.dart` for the running development site. For browser development, configure a proper local CORS origin rather than disabling browser security. Create your own synthetic test users. Never reuse demonstration passwords outside a disposable local environment.

- [Architecture](docs/ARCHITECTURE.md)
- [Setup](docs/SETUP.md)
- [Demo video](https://github.com/suman1406/Flutter-Multi-User-Chat-as-a-Frappe-Custom-App/releases/download/v1.0/Frappe_chat.mp4)

Not a verified production messaging service. Before deployment, review token handling, authorization, CORS, rate limiting and data retention. Do not commit real credentials or messages.
