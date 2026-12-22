# VIBING

This is the code repository for the CS 2790R project `VIBING: Visual INtuition-Based Interaction for Natural Generation from Painters & Artists` at Harvard University.

This project is powered by [`Svelte`](https://github.com/sveltejs/svelte).

## Project Report
For detailed information about the project, methodology, and results, please refer to the [Project Report](https://pub-129b2c8482dc4a708130441b9822b989.r2.dev/VIBING.pdf).


## Demo

**Live Demo**: [https://vibing-qk67.onrender.com](https://vibing-qk67.onrender.com)

**Note**: The demo has been beautified and the user interaction experience has been slightly improved by Lingze after the class. However, the core logic and functionality of the original prototype remain unchanged.

**Maintenance**: This live demo is currently maintained by Lingze (GitHub: [@untakenJ](https://github.com/untakenJ)). If the API tokens are exhausted, please contact him.




<!-- ## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```bash
# create a new project in the current directory
npx sv create

# create a new project in my-app
npx sv create my-app
``` -->

## Installation

First, install the dependencies:

```bash
npm install
```

**Note**: The project uses `@sveltejs/adapter-node` for Node.js deployment. If you haven't installed it yet, it will be installed with `npm install`.

## Environment Setup

For a new local installation, copy the example file and fill in the three keys in `.env.local`. If the file already exists, edit it directly.

```bash
cp env.example .env.local
```

| Server environment variable | Where to get the key | Used for |
| --- | --- | --- |
| `OPENAI_API_KEY` | [OpenAI](https://platform.openai.com/api-keys) | Image descriptions and chat |
| `IMGBB_API_KEY` | [ImgBB](https://api.imgbb.com/) | Sketch uploads |
| `COMFY_API_KEY` | [Comfy Platform](https://platform.comfy.org/profile/api-keys) | Text-to-image and image-to-image generation with Stable Diffusion 3.5 Large Turbo |

### Upgrading an existing installation

VIBING uses [Comfy's Stability AI compatibility API](https://comfy.org/stability/). Create a Comfy API key and add credits to the same workspace. Set `COMFY_API_KEY` locally and on your deployment platform. The old Stability AI key cannot authenticate with Comfy. Keep your existing OpenAI and ImgBB keys.

Keep all three keys on the server. Do not add a `VITE_` prefix or commit files containing real keys.

## Developing

Once you've installed dependencies with `npm install` , start a development server:

```bash
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building for Production

### Prerequisites

For a local production preview, copy the example file if you do not already have a `.env.production` file.

```bash
cp env.production.example .env.production
```

Set `OPENAI_API_KEY`, `IMGBB_API_KEY`, and `COMFY_API_KEY` in `.env.production`. For a hosted deployment, set the same variables in the hosting platform's dashboard. The Node server reads them at runtime.

### Build Commands

1. **Build the production version:**
   ```bash
   npm run build
   ```
   The configured Node adapter writes the production build to `.output`.

2. **Preview the production build locally:**
   ```bash
   npm run preview
   ```
   This starts a local server to preview the production build (default port: 4173).

### Deployment

The project uses `@sveltejs/adapter-node` for Node.js deployment, which is suitable for platforms like Render, Railway, or any Node.js hosting environment.

#### Deploying to Render

1. Open the existing Web Service in the [Render Dashboard](https://dashboard.render.com/). For a new deployment, connect the GitHub repository and create a Node Web Service with Node.js 18 or higher. Use `npm install && npm run build` as the build command and `npm start` as the start command.
2. Under **Environment → Environment Variables**, set `OPENAI_API_KEY`, `IMGBB_API_KEY`, and `COMFY_API_KEY`. If upgrading, add the Comfy key and keep the other two keys. Render supplies `PORT` automatically.
3. If the updated code is already live, select **Save and deploy**. If you are about to push the code, select **Save only** and deploy the updated commit from the linked branch. With automatic deploys disabled, use **Manual Deploy → Deploy latest commit**. See [Render's environment variable guide](https://render.com/docs/configure-environment-variables).
4. Test **Generate with Prompt**, then draw on the result and test **Generate with Prompt and Image**.

If image uploads fail with HTTP 413, set `BODY_SIZE_LIMIT` to `10M` in Render and redeploy. The [SvelteKit Node adapter](https://svelte.dev/docs/kit/adapter-node#Environment-variables-BODY_SIZE_LIMIT) defaults to `512K`.

#### Other Deployment Platforms

- **Vercel/Netlify**: May need to switch back to `@sveltejs/adapter-auto` or use platform-specific adapters
- **Node.js servers**: Current setup with `adapter-node` is ready
- **Static hosting**: Would require switching to `@sveltejs/adapter-static`

Set the three server variables listed in [Environment Setup](#environment-setup) in your hosting platform's environment settings.

> For more information about adapters, see [SvelteKit adapters documentation](https://svelte.dev/docs/kit/adapters).

## Local Development Demo

Once the service is running with `npm run dev`, you may access the application through the browser. The default port would be `5173`. The final version of our application can be accessed with [http://localhost:5173](http://localhost:5173) and the baseline system is at [http://localhost:5173/vibing_baseline](http://localhost:5173/vibing_baseline).
