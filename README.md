# Ariviti Component Library

Explore 48 proposed designs across 16 reusable components using content from 51 marketing pages. This interactive prototype lets reviewers compare the original layouts with proposed Ariviti designs and try changes before CMS implementation.

## Try a design

1. Open the GitHub Pages site or download [index.html](index.html) and open it in a browser. The interactive controls require JavaScript.
2. Choose **Pages** to step through a page in order, or **Components** to see where a component appears.
3. Select **Compare** to see the marketing original alongside the proposal.
4. In **Configure > Content**, change a heading. Under **Layout > Design**, switch designs and check that the new heading stays in place.
5. For components with repeating entries, use **Items > + Add item** to try a longer list. Check the result at a narrow browser width.

Edits stay in memory. Reload to restore the examples. Forms are for preview only. Use sample data.

## Repository contents

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Standalone website with embedded styles, scripts and assets |
| [APPROACH.md](APPROACH.md) | How the designs were grouped, built and tested, with a worked example |
| [reference.txt](reference.txt) | Website, prototype and library links |
| [PROMPTS.md](PROMPTS.md) | Consolidated brief and chronological summary of the requests behind the prototype |

## Publish on GitHub Pages

1. Open the repository on GitHub.
2. In **Settings > Pages**, under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then save. When deployment finishes, use **Visit site** on the Pages settings screen.

The repository root is published. Treat the README, prompt history and any additional files as public.

## Update the site

Replace index.html with the latest standalone export and commit it to main. Put any extra public pages or assets in the repository and use relative links such as ./assets/logo.svg. Keep review notes outside the repository.

The original workspace uses library-src to assemble and test the export. Hosting requires no Node.js installation, application server or CMS.

See [GitHub Pages publishing settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
