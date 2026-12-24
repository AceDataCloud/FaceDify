# Face Transform privacy policy

Effective date: 2026-10-07. Maintainer/contact: Ace Data Cloud, dev@acedata.cloud.

This plugin sends your API key in an HTTPS Authorization header to `api.acedata.cloud`. It sends the inputs you choose for the selected Face Transform operation, including image URLs, transformation settings and optional callback details. The service can fetch images from these URLs. Face images, landmarks and liveness results may contain sensitive biometric data. Use only images you have permission to process. A swap callback can deliver the result to your chosen endpoint. Choose a destination you trust. The API receives ordinary connection metadata, including the Dify server's IP address, and usage information required to operate and bill the service.

The plugin's only direct API recipient is Ace Data Cloud. API processing, retention and service providers follow the [Ace Data Cloud privacy policy](https://platform.acedata.cloud/privacy). The plugin passes reference URLs to the API without fetching those references itself. It returns public result fields and output links to Dify. Dify may fetch or render the links under your deployment's policies.

The plugin excludes credentials, private stored request bodies, account/routing metadata and raw service-error details from normalized outputs. It has no database, telemetry or additional persistent storage. Dify handles credential storage, workflow histories and downstream rendering. The plugin does not promise API-side zero retention.

Remove the credential from Dify or revoke it in the Ace Data Cloud console to stop use. Contact dev@acedata.cloud for API data questions and your Dify administrator for local history.
