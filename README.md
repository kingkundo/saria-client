# saria-client

Saria's public OAuth client identity for connectors (MCP servers).

`client.json` is an OAuth Client ID Metadata Document (CIMD). Its address,
`https://kingkundo.github.io/saria-client/client.json`, is Saria's client ID: a sign-in server
fetches it to learn the app's name, logo and the loopback addresses it returns to
(`http://127.0.0.1/callback`, on whatever port Saria picks, as RFC 8252 allows).

Nothing secret lives here, and nothing here is personal. Served by GitHub Pages from `main`.
Keep `client_id` exactly equal to the file's URL, and keep the file small (under 5 KB).
