# PromptPix | Multimodal Prompt Engineering Studio

PromptPix is a React application for turning reference images into descriptive image-generation prompts, refining text prompts and optionally generating images. It uses Google's generative AI SDK rather than a custom-trained vision model.

## Features

- Single-image and batch image-to-prompt workflows with selectable visual styles.
- Text-to-image generation, prompt refinement (concise or descriptive), and model-generated prompt feedback.
- Structured JSON rating and feedback via a Gemini response schema.
- Browser-local single and batch history, previews and export utilities.

## Stack and control flow

React + TypeScript + Vite → `services/geminiService.ts` → Gemini 2.5 Flash for image analysis/refinement, Gemini 2.5 Pro for prompt feedback, and Imagen 4 for image generation. `App.tsx` coordinates the workflows; `components/` holds upload, editing, display and batch controls; `utils/` handles files and exports.

## Run locally

```sh
git clone https://github.com/RaghuSasidhar/PromptPix.git
cd PromptPix
npm install
```

Create `.env.local` with your own development API key:

```env
GEMINI_API_KEY=your_development_key
```

```sh
npm run dev
# Optional: npm run build
```

**Status:** application code with external model integrations, subject to access, model availability and quotas. Prompt ratings are model opinions, not an independently measured evaluation score. The Vite setup embeds the development key in browser code; a server-side API proxy and stronger error handling are needed before public deployment. Do not commit credentials or upload sensitive images.
