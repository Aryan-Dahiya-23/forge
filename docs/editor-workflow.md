# Verify the editor workflow

## Establish a workspace

Open `/documents` in a fresh browser profile. [Middleware](../src/middleware.ts) assigns a `docforge-workspace-id` HTTP-only cookie. [Workspace initialization](../src/lib/workspace.ts) uses that ID to find or create a database record.

Create a document from a template, give it a distinctive title and add a step and a callout. Wait for the save request to finish, then reload. If the library looks empty, check the hostname, browser profile and cookie before investigating the database. A separate browser profile can have a different workspace.

## Compare autosave and snapshots

1. Save a named checkpoint through the version history controls if prompted for a name. Record the first step’s wording.
2. Edit the first step, let autosave finish and reload. Check that the latest text persists.
3. Use a disposable document to restore the earlier version. Confirm the original wording returns. Inspect the [document routes](../src/app/api/documents) and the [Prisma models](../prisma/schema.prisma) if the version list is empty.

## Check an AI edit

Select a short, non-sensitive paragraph and request a rewrite. The [rewrite handler](../src/app/api/ai/rewrite/route.ts) reads `text` and `action` from JSON and streams the provider response.

| HTTP status | First check |
| --- | --- |
| 400 | Valid JSON, supported action and a nonempty selection up to 8,000 characters |
| 500 | Both DeepSeek settings present in the server environment |
| 502 | Provider response and configured model |

Restart the development server after changing credentials.

## Inspect exports

Export the same document in all three formats. Compare heading order, numbered steps and callouts. Read the Markdown as plain text and open the HTML in a browser. The [PDF helper](../src/lib/export/pdf.ts) opens the browser print dialog. Choose **Save as PDF** and inspect page breaks in the preview. Start with the [export serializers](../src/lib/export) if a block loses content across formats.
