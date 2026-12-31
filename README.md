# NOVA NEWS WhatsApp Service

A separate WhatsApp delivery service for NOVA NEWS. It does not modify the Android app or its APK workflow.

## Runtime settings

Set these as private environment variables on the host. Never commit real values:

- `PORT`: supplied by the host, or 3001 for local testing.
- `API_SECRET`: a long, random secret used to protect admin and messaging endpoints. The service refuses to start if it is missing.
- `WHATSAPP_PHONE`: the additional WhatsApp account number in international digits-only format.
- `AUTH_DIR`: persistent session directory. Recommended: `/data/whatsapp-auth`.

The persistent volume must be mounted at `/data`. Never upload the auth directory or share its contents.

## Endpoints

- `GET /health`: public health check.
- `GET /admin/status`: protected connection status and current pairing code.
- `POST /admin/pair`: protected pairing-code request.
- `GET /messages/groups`: protected list of groups joined by the linked account.
- `POST /messages/send-group`: protected message send to a selected group.

Every protected request requires `Authorization: Bearer API_SECRET`.

## Important

Baileys is an unofficial WhatsApp Web integration, not the official WhatsApp Business Platform API. It may stop working when WhatsApp changes its protocol and use can lead to account restrictions. Use only the additional account and follow WhatsApp's terms.

This service is separate from the NOVA NEWS feed. Connect the feed only after WhatsApp pairing and a manual test succeed.
