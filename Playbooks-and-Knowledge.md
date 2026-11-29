# Playbooks and knowledge

Response procedures, reference documents, the knowledge base the AI reads, and AI skills. Viewer can read. Analyst and above can edit most of it. Admin manages AI skills.

## Playbooks and SOPs

Route: `/sop`.

- Search, then pick a playbook from the library. Its numbered steps are parsed from the article. Each shows a trust tag (APPROVED, REVIEWED, DRAFT or EXTERNAL), a version and a review date.
- **Start in a case** runs the playbook against a case.
- **Edit** (analyst and above).
- **Export PDF** prints the playbook from the browser.
- **New playbook** (analyst and above) opens the knowledge base.

**SOP documents** are PDF, DOCX or TXT files the AI reads as reference. Analysts upload and delete them. Statuses: pending, indexed, failed. They do not become playbooks.

## Knowledge base

Route: `/knowledge`. Sections:

- **Vault:** Markdown articles. Create new ones, import an Obsidian vault as a zip (dry run first), search, and filter by status. The editor has preview and edit, save or save as draft, publish, archive, a link picker, backlinks, tags, REVIEWED and VERIFIED trust buttons, and version history. Links of the form `?article=<id>` open a specific article.
- **Quick notes:** short facts for the AI, such as "10.20.0.5 is our Nessus scanner". Search, edit and delete. Refreshes every 10 seconds.
- **Payload reference:** a read-only, searchable reference, with a sync action.
- **Learned from feedback:** items the AI learned from analyst feedback. You can turn one into a note.
- **Test:** paste an alert payload to preview what the knowledge base would match.

The PayloadsAllTheThings reference syncs weekly. Control it with `knowledge_pat_enabled` and `knowledge_pat_url`.

## AI skills

Route: `/ai-skills`. Viewer can read. **Admin** can change.

Skills are procedures the AI investigator loads when a case matches them. There are 15 built-in skills.

- **New skill** (admin): a name, a description and content from a template. Names are saved in lower case.
- Each skill can be expanded, turned on or off, edited and deleted.
- Built-in skills cannot be edited. Save a copy to change one.
