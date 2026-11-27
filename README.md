# Tolstoy for Claude

The Tolstoy plugin connects Claude to your **Tolstoy** workspace: your store's products, your media library, uploads, saved models, templates, projects, AI widgets, credit usage, and store analytics.

The plugin adds one remote MCP server and two skills.

| Server | Endpoint |
| --- | --- |
| **Tolstoy** | `https://apilb.gotolstoy.com/mcp/v1/claude/mcp` |

The server uses Streamable HTTP and OAuth 2.1 with PKCE. There is no API key to paste: Claude runs the Tolstoy sign-in when you first connect.

## Skills

- [`tolstoy-product-media`](skills/tolstoy-product-media/SKILL.md): confirm a product in your store, shortlist the library media that fits it, and upload what is missing.
- [`ecommerce-analytics`](skills/ecommerce-analytics/SKILL.md): plan and add analytics to a store with the Tolstoy SDK, and judge the numbers against benchmarks.

## Tools

**Store and brand**

- `search_products`: find products in your store's catalog, with their variants and ids.
- `connect_products`: open the Tolstoy panel to connect your product catalog: a Shopify store, a product file, or a feed.
- `get_brand_context`: read your store's brand profile: logos, colors, fonts, audience, and size guide.
- `get_store_analytics`: read a store's analytics report: its Tolstoy widgets, and the event and shopper counts of each event it sends with the Tolstoy SDK.

**Media library**

- `search_media` / `get_media`: search your library videos and images, and read an item's details: tagged products, creator, expiry, and source file.
- `update_media`: change a media item's name, star, creator, expiration date, and product tags.
- `analyze_media`: ask one question about a video or audio file. It spends credits and changes nothing in your library.
- `upload_media_from_panel`: open the Tolstoy panel and pick files to upload to your library.
- `start_media_upload` / `finish_media_upload`: upload a local file to your library from a client that can run shell commands.

**Models, templates, and projects**

- `search_fashion_models` / `save_fashion_model`: find your saved models, and save existing images of one person as a new saved model.
- `get_generation`: read the status of a model save.
- `search_templates` / `get_template`: find and read content templates.
- `search_projects`: list your projects and their folders.

**AI widgets**

- `list_widgets`: list the storefront widgets, landing pages, and app blocks Tolstoy hosts for your store.
- `create_widget`, `open_widget`, `run_widget_command`, `preview_widget`: create a widget from a template, work on its code, and preview it.
- `publish_widget` / `discard_widget_changes`: make the current version live, or return to the last published one.
- `get_widget_history` / `get_widget_clone_url`: read a widget's saves, and get its git URL.

**Workspace**

- `get_usage`: read your workspace's credit balances and usage for this billing period.
- `list_workspaces` / `switch_workspace`: list your Tolstoy workspaces, and bind the connection to another one.
- `open_tolstoy`: open Tolstoy in Claude to browse your library, models, templates, and conversations by hand.

Claude also shows an interactive Tolstoy panel inline in chat. The panel calls a few more tools that the model does not see.

## Install

In Claude Code, load a clone of this repository with `claude --plugin-dir .`. To connect only the server, add a custom connector in Claude with the endpoint above.

On first use, sign in to Tolstoy and choose the workspace to connect. A connection is bound to that workspace; `switch_workspace` moves it to another workspace you belong to.

## Privacy, terms, and support

- [Privacy policy](https://www.gotolstoy.com/privacy-policy)
- [Terms of use](https://www.gotolstoy.com/terms-of-use)
- Support: [help.gotolstoy.com](https://help.gotolstoy.com/en/) or [support@gotolstoy.com](mailto:support@gotolstoy.com)
- Security overview: [gotolstoy.com/security](https://www.gotolstoy.com/security)

## License

[MIT](LICENSE)
