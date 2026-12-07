# D1 Manager

D1 Manager is a web UI and API for Cloudflare D1, a serverless SQL database. It provides a user-friendly interface for managing databases, tables, and records, as well as an API for performing operations programmatically. D1 Manager simplifies database management, enabling users to focus on their data.

[![semantic-query-demo](./images/semantic-query-demo.gif)](https://storage.jacoblin.cool/semantic-query-demo.mp4)

## Features

- [x] Multiple D1 Databases
- [x] List all tables in a database
- [x] Show table schema
- [x] Run SQL queries
- [x] Run Semantic Queries (OpenAI API or Cloudflare AI Worker)
- [x] Edit table data through UI
- [x] I18n support (English, Chinese, Spanish, Japanese) [add more](./locales/) ([Online Editor](https://fink.inlang.com/github.com/JacobLinCool/d1-manager))
- [x] API support (see [routes/api](./src/routes/api/) for details)

## Setup

### Cloudflare Workers

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/JacobLinCool/d1-manager)

1. Click **Deploy to Cloudflare** above, or fork this repo and connect it with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) in the Cloudflare dashboard:
    - Build command: `pnpm build`
    - Deploy command: `npx wrangler deploy`
2. Or deploy from your terminal (requires Node.js and pnpm):

    ```sh
    pnpm install
    pnpm run deploy
    ```

    To test the production build locally in the Workers runtime, run `pnpm build && npx wrangler dev`.

3. Protect your Worker URL with [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-public-app/).
4. **Bind databases** to `DB` or `DB_*` under your Worker's **Settings** > **Bindings** (or declare `d1_databases` in `wrangler.jsonc`). You can also list or create D1 databases from the terminal with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) (for example, `cf d1 list`).

> Note: This project deploys to Workers with `@sveltejs/adapter-cloudflare`, [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/), and `wrangler.jsonc` because `cf` and [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) do not support SvelteKit project builds yet. Once SvelteKit support is available in `cf`, you can convert `wrangler.jsonc` with `cf migrate`.

### Cloudflare Pages

1. Fork this repo
2. Setup a **Cloudflare Pages** with the forked repo
    - Select the **SvelteKit** framework preset.
    - Build command: `npm run build`
    - Build output directory: `.svelte-kit/cloudflare`
3. Use **Cloudflare Access** to protect your site
    - The default access rules only restrict access to preview pages, so make sure to add other urls you want protected.
4. **Bind databases** to `DB_*` environment variables

![bind-d1](./images/bind-d1.png)

> Note: You can bind multiple databases to the manager. In this example, `DB` will be `default` in the UI, and `DB_test` will be `test`.

### Environment Variables

Some plugins (e.g. Semantic Query) require additional environment variables to be set.

![set-env-var](./images/set-env-var.png)

Also, there are some configuration options that can be set through environment variables.

- `SHOW_INTERNAL_TABLES`: Show internal tables (`splite_*` and `d1_*`) in the UI.

#### Semantic Query

You can use OpenAI API or Cloudflare AI Worker to run Semantic Query.

OpenAI API:

- `OPENAI_API_KEY`: OpenAI API key for Semantic Query.
- `OPENAI_API_URL`: You may use this with Cloudflare AI Gateway to proxy requests to OpenAI API.
- `OPENAI_MODEL`: OpenAI API model for Semantic Query. Default to `gpt-4.1-mini`.

Cloudflare AI Worker:

- `AI`: Bind a Cloudflare AI Worker to this variable.
- `CFAI_MODEL`: Cloudflare AI Worker model for Semantic Query. Default to `@cf/mistral/mistral-7b-instruct-v0.1`.

## Screenshots

![tables](./images/tables.png)

![run-query](./images/run-query.png)

![table-browser](./images/table-browser.png)

![add-record](./images/add-record.png)

![semantic-query](./images/semantic-query.png)

> Semantic Query uses OpenAI GPT-4.1 Mini to translate natural language queries into SQL.
