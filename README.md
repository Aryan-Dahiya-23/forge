# DocForge

DocForge is a structured, schema-driven document editor designed for writing calm, product-first SOPs, guides, and documentation. Built with a focus on typography, structure, and clean user experience, it features custom block structures, AI-powered writing assistance, and professional publishing exports.

---

## Key Features

- **Schema-Driven Blocks**: Custom-designed structural components like `Step` lists, variant-based `Callout` cards (Note, Tip, Warning), and `Screenshot` layout modules.
- **Drag-and-Drop Reordering**: Smooth, native-feeling drag handle interaction across all top-level structural blocks.
- **AI-Native Editing**: Streams inline suggestions (Rewrite, Expand into Steps, Simplify) using DeepSeek AI directly via ProseMirror transactions.
- **Calm UX & Notifications**: Built with a strict feedback philosophy. Success toasts are omitted for instant actions to prevent notification fatigue, focusing toasts on errors, long-running operations (like PDF generation), and destructive actions.
- **Robust Auto-save & Version History**: Real-time debounced saving with automatic change detection, manual snapshot creation, and full draft restoration.
- **Instant Publishing & Export**: Multi-format exports including standard Markdown, fully-styled standalone HTML, and print-ready PDFs.
- **Starter Templates**: Kickstart documents with pre-configured structures like Onboarding Checklists, Troubleshooting Guides, and Feature Release Notes.

---

## Tech Stack

- **Framework**: Next.js (App Router)
- **Editor Core**: TipTap & ProseMirror
- **Database**: PostgreSQL (Supabase)
- **ORM**: Prisma
- **Styling**: Tailwind CSS & shadcn/ui
- **AI Provider**: DeepSeek API (OpenAI SDK client)

---

## Getting Started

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

## Project Structure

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
