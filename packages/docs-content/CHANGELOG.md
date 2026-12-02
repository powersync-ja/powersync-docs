# @powersync/docs-content

## 0.1.0

### Minor Changes

- 3b5fab8: Split each connector snippet into an authenticator snippet and a mutation uploader snippet, so apps can set up downloads first and add uploads later.

  - `connectors/*` is replaced by `authenticators/{custom,supabase}/<sdk>` and `uploaders/{reference-write-endpoint,supabase}/<sdk>`. Each authenticator and uploader snippet has a `connect()` function. The uploader's `connect()` passes the authenticator and the uploader, and replaces the authenticator's.
  - `CONNECTOR_URL_PLACEHOLDER` is renamed to `INSTANCE_URL_PLACEHOLDER`. The `custom` authenticators and `reference-write-endpoint` uploaders contain it.
  - `CONNECTOR_IDS` and `ConnectorId` are replaced by `AUTHENTICATOR_IDS`, `UPLOADER_IDS`, `AuthenticatorId`, and `UploaderId`.
  - The snippets use the split connector API (an authenticator and a mutation uploader instead of a backend connector), and state the minimum SDK version that they require in their first lines. The Kotlin Supabase snippets use `SupabaseAuthenticator` and `SupabaseUploader` from the Kotlin SDK's Supabase integration.

## 0.0.1

### Patch Changes

- 3c9946a: Initial release: connector snippets, write path prompts, and write path diagrams from the PowerSync docs.
