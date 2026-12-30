# Ariviti Template Library

Two complete sets built on the Ariviti brand system. Use one set per file.

- **Clean:** white, navy, coral. Calm and corporate. Use it for proposals, status, client delivery, and internal work. If unsure, use Clean.
- **Magazine:** cream, charcoal, coral, navy. Editorial, with large type and colour-block pages. Use it for points of view, brochures, events, and keynotes.

## Before you start
Install the brand fonts on every machine that will use the templates (both are free on Google Fonts): **Space Grotesk** (headings) and **Plus Jakarta Sans** (body). Without them PowerPoint and Word substitute a default font and spacing will shift.

## What is in each set
| File | Use it for |
|---|---|
| PowerPoint / *_Presentation.potx (16:9) | Sales decks, proposals, project and status reviews, reports, internal updates, BU decks. 51 layouts (Clean) / 61 layouts (Magazine) |
| PowerPoint / *_Print_Letter.potx (US Letter) | Brochure cover, inside pages and back cover; sales one-pager; case-study one-pager; datasheet; event flyer |
| Word / *_Document_Starter.dotx | Blank document with every style demonstrated |
| Word / *_Report_POV.dotx | Reports, points of view, whitepapers (cover, contents, summary, appendix) |
| Word / *_Proposal.dotx | Client proposals (cover, approach, deliverables, investment, acceptance) |
| Word / *_SOW_Project_Charter.dotx | Statements of work and project charters (scope, RACI, risks, change control, sign-off) |
| Word / *_Case_Study.dotx | Two-page client stories |
| Word / *_Status_Report.dotx | Weekly or monthly RAG status reports |
| Word / *_Meeting_Minutes.dotx | Minutes, decisions and action log |
| Word / *_Memo_Letter.dotx | Memos and letters |
| WEB / pages / *_Page.html | Web page starter: hero, results, cards, process, table, quote, contact |
| SOCIAL / *.html | LinkedIn post, LinkedIn banner, and link-preview image in both sets; email signature |

`Ariviti_Clean_Layout_Catalog.pdf` and `Ariviti_Magazine_Layout_Catalog.pdf` show every PowerPoint layout with its name. Pictures, charts and tables show as empty placeholders in the catalog.

## How to use
**PowerPoint:** double-click a .potx to start a new deck. Home > New Slide shows layouts in numbered groups: 01-09 covers, dividers, agenda; core content; data; frameworks; project delivery; closing. Insert > Header & Footer adds footer text and slide numbers. Charts and tables pick up brand colours automatically; new tables use the "Ariviti Table" style.
**Word:** double-click a .dotx to start a new document. Replace the grey italic prompt text and delete any section you do not need. Use the Styles pane (Heading 1-4, Lead, Callout, Kicker, Stat Number, Table Text) rather than manual formatting. On the contents page, right-click and choose Update Field. Word files are US Letter; use Layout > Size > A4 if you work in A4.
**Web and social:** copy the .html file, open the copy in a text editor, and replace the sample text. Open it in a browser to check it. SOCIAL/README.md explains how to export an image.

## What you can and cannot change
| You can | You cannot |
|---|---|
| Change text, pictures, charts, tables, and icons | Change theme colours, fonts, or the logo |
| Add, remove, and reorder slides, pages, and sections | Mix Clean and Magazine in one file |
| Copy a layout and rearrange its existing elements | Edit the master, or shrink text to make it fit |
| Set page size to A4 in Word | Save changes over the shared template files |

## If no template fits
Give Claude the `LLMs.md` file from TABS and the nearest template, and describe what you need. Section 10 of `LLMs.md` has the instructions. Check the result against the layout catalog before you use it.

## Tips
- One message per slide; put the message in the title.
- Dark layouts for openers, dividers and closers; light layouts for content.
- Keep the status-report colours (green, amber, red) for status only.

## Type scale (fixed, no auto-shrink)
Text boxes never resize or shrink text as you type; sizes are set once and cascade like HTML:
- Title = H1 (Clean 28pt, Magazine 32pt, Space Grotesk bold)
- Headings inside layouts = H2 (16pt bold)
- Body level 1 = P (16pt; 14pt inside layout columns), level 2 = 14pt, level 3 = 12pt (Tab / Shift+Tab or Increase/Decrease List Level)
- Small labels and captions = 10-12pt
If text does not fit, shorten it or split the slide rather than shrinking the font.
