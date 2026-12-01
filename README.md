# pp-browser

Tools to integrate PonchoPay on the browser

## Usage

There are 2 ways to use this package:

### HTML import

You can import the compiled file directly from our servers:

```html
<script
  src="https://pay.ponchopay.com/api/integration/generic/asset/pp-browser.<version>.min.js"
></script>
```

After this HTML declaration, you will be able to use the web components.

### NPM installation

You can install the module from `npm` (or the package manager of your preference):

```bash
npm i @ponchopay/pp-browser
```

After this command, you can import the web componet like this:

```js
import '@ponchopay/pp-browser';
```

## Using the web components

This library injects 2 new HTML elements:
- [pp-payment](https://github.com/ponchocare/pp-browser/blob/master/docs/pp-payment.md): This web component simplifies the payment initialisation directly from the browser.
- [pp-subscription](https://github.com/ponchocare/pp-browser/blob/master/docs/pp-subscription.md): This web component simplifies the subscription initialisation directly from the browser.

## Considerations

Unfortunately, these web components require the `HTMLElement` class to exist which means that it is not suitable for Server Side Rendering (SSR) applications.
There are, however, some techniques that can be used to mitigate this.

### SvelteKit

When using SvelteKit, the components' import can be pushed to the `onMount` event:

```svelte
<script>
	import { onMount } from 'svelte';

	onMount(async () => {
		await import('@ponchopay/pp-browser');
	});
</script>

<pp-payment>It worked!</pp-payment>
```

Alternatively, the route can be made non-ssr by exporting [`export const ssr = false;`](https://kit.svelte.dev/docs/page-options#ssr) in the `+page.js` file.

## Integrating with an AI coding agent

The [PonchoPay API docs](https://ponchocare.github.io/ponchopay-api-docs/) have a prompt to give AI coding agents such as Claude Code, Cursor or GitHub Copilot: see [Integrate with an AI agent](https://ponchocare.github.io/ponchopay-api-docs/getting-started/ai-agents/). The whole of the docs is also in one file for agents: [`llms-full.txt`](https://ponchocare.github.io/ponchopay-api-docs/llms-full.txt).

If you're an agent adding this package to an application:

- Read [`llms-full.txt`](https://ponchocare.github.io/ponchopay-api-docs/llms-full.txt) before writing code, especially Payment lifecycle, Authentication and the Webhooks overview.
- Build against demo (`https://demo.ponchopay.com/`) with the integration key in an environment variable. Never put the key in browser code, logs or the repository.
- Change order state only from verified webhooks, never from the redirects. Skip webhooks whose `id` you've already handled.
- Compute each `token` on your server from its `metadata` and render it into the page.
- The token signs only `metadata`, so anyone can change the amount in the browser. Check `payment.amount` in the webhook before allocating, and create fixed-price subscriptions from the server instead of with `<pp-subscription>`.
- Load the hosted script with an exact version. See the [browser SDK page](https://ponchocare.github.io/ponchopay-api-docs/sdks/browser/) for which versions are hosted.

## Development

### Linting and formatting

To scan the project for linting and formatting errors, run

```bash
npm run lint
```

To automatically fix linting and formatting errors, run

```bash
npm run format
```

### Testing the project

To run the unit tests, run

```bash
npm run test:unit
```

To run the end-to-end tests, run

```bash
npm run test:e2e
```

The end-to-end tests use [Playwright](https://playwright.dev/) with Chromium and start their own development server automatically.
If Chromium has not been installed yet, install it first with `npx playwright install chromium`.

### Tooling configs

For most of the tools, the configuration is in the `package.json` to reduce the amount of files in the project.

## Local Demo with `vite`

```bash
npm run start
```

This command will initiate a development server and open the `example/index.html` page automatically.
Feel free to browse this page to find examples on how to use the components.
