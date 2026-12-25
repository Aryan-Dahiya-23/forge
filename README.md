# DocForge

Write a procedure as editable steps, callouts and screenshots. Rewrite a selected passage with AI, restore a previous draft or export the finished guide as Markdown, HTML or PDF.

**[Live demo](https://forge-aryan.vercel.app)** · [Local setup](#getting-started) · [Editor walkthrough](docs/editor-workflow.md) · [Editor source](src/components/editor)

## Try the editor

Start with the onboarding checklist. Add a warning before a step, save a snapshot, then select a paragraph and expand it into steps. Compare the result with the saved version. Use sample text for AI edits because the selection goes to DeepSeek.

The library belongs to a [browser workspace](src/lib/workspace.ts). Return with the same browser profile to find your drafts.

## How a paragraph becomes editable steps

```mermaid
flowchart LR
  A[Selected text] --> B[Next.js rewrite route]
  B -->|Stream| C[Suggestion]
  C -->|Rewrite or simplify| D[Text replacement]
  C -->|Expand| E[Numbered step nodes]
  D --> F[Tiptap document]
  E --> F
```

The [rewrite route](src/app/api/ai/rewrite/route.ts) streams a response to the [editor](src/components/editor/ai/stream-ai.ts). When the writer applies a suggestion, the [edit handler](src/components/editor/ai/apply-ai-result.ts) replaces the captured range through ProseMirror. A rewrite keeps the surrounding structure. An expansion creates numbered nodes that the writer can edit and reorder individually.

| Editor behavior | Implementation |
| --- | --- |
| Drag steps, insert screenshots and highlight warnings | [Custom Tiptap nodes](src/components/editor/nodes) |
| Save the current draft after 1.5 seconds of inactivity | [Autosave hook](src/components/editor/use-autosave.ts) |
| Keep a checkpoint the writer can restore after later edits | [Version history](src/lib/versions.ts) |
| Convert the same document to Markdown, HTML or a printable PDF | [Export helpers](src/lib/export) |

Next.js serves the editor and API routes. Prisma stores workspaces, documents and snapshots in PostgreSQL. The UI uses Tailwind CSS and shadcn/ui.

## Getting started

Use Node.js 22, npm and a fresh PostgreSQL database. From the repository root, copy the environment template.

```sh
cp .env.example .env
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Application connection to PostgreSQL |
| `DIRECT_URL` | Direct Prisma migration connection to the same database |
| `DEEPSEEK_API_KEY` | Server credential for rewriting selected text |
| `DEEPSEEK_MODEL` | Model identifier for the rewrite endpoint |

For local PostgreSQL both database URLs can point to the same direct connection. Configure the DeepSeek values when testing AI actions.

```sh
npm ci
npx prisma migrate deploy
npm run dev
```

Open [the document library](http://localhost:3000/documents). Create a document and reload it in the same browser profile to check persistence. See [Verify the editor workflow](docs/editor-workflow.md) for a walkthrough of snapshots, AI suggestions and exports.

## Development commands

- `npm run lint` checks the source with ESLint.
- `npm run db:migrate` creates and applies a development migration after a schema change.
- `npm run db:studio` opens Prisma Studio for inspecting workspaces, documents and versions.
- `npm run build` generates Prisma Client and builds Next.js. Use `npm start` to serve that build.

## Project structure

```
├── prisma/                  # Database schema & migrations
├── src/
│   ├── app/
│   │   ├── api/             # Document CRUD, version snapshots, & AI stream routes
│   │   ├── documents/       # Document list and main Editor routes
│   │   └── globals.css      # Core styles and design system overrides
│   ├── components/
│   │   ├── editor/          # TipTap editor core, plugins, & export controls
│   │   │   └── nodes/       # Custom nodes (Step, Callout, Screenshot)
│   │   ├── layout/          # Document sidebar navigation & shell controls
│   │   └── ui/              # shadcn base design system primitives
│   └── lib/                 # Shared data layers and export helpers
```

---

## License

This project is open-source and available under the MIT License.
