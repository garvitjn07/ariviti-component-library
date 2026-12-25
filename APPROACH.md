# How we designed the Ariviti component library

The library answers a practical question. Can an editor change how a section looks without entering its content again? We reviewed 51 marketing pages, identified 70 designs and grouped them into 16 component families. Those families organize the prototype. Any changes to the CMS still need a separate review.

## 1. Start with pages

Record each section in page order, including navigation and footers. For each one, capture its purpose, editable fields, repeated items and interactions. Keep a link between each example and the page where it appeared.

**Pages** lets a reviewer follow that original sequence. **Components** brings related examples together so a designer can compare how different pages solve the same problem.

## 2. Decide what can be shared

Group examples when the same fields and editing actions make sense across designs. Test the decision by switching designs with real content, including long labels and missing optional fields.

| Examples | Shared content | What changes with the design |
| --- | --- | --- |
| Careers hiring stages and Fraud Alert instructions | Ordered steps with titles and descriptions | Step markers, spacing and card layout |
| Service and industry introductions | Heading, supporting copy and action | Placement of text and artwork |
| Team directory and service cards | Repeated entries with headings and supporting text | Grid, panel or list presentation |

If a new design needs different behavior, check whether the existing family can support it. For example, a filterable job search needs selection and result updates that a static card grid does not provide.

## 3. Build the proposal alongside the original

Preserve the marketing layout in **Compare**. Apply Ariviti typography, spacing, colors and artwork to the editable preview. Use the website for page context, TABS for visual patterns and the Admin Console for familiar editing controls.

Keep changes local to the selected example. Two pages can use the same family while keeping independent text, formatting and design choices.

## 4. Test a design change

1. Find the Careers hiring steps and open **Configure**.
2. Under **Content**, make headings bold. Under **Items**, add a step called “Meet the team” and move it to second place.
3. Under **Layout → Design**, choose the Fraud Alert cards and then the Layout Gallery sequence.
4. Check that “Meet the team” stays second and bold in both designs. Open **Compare** and verify that the original still has its initial steps.

This exercise checks three decisions at once. Formatting applies to future entries, each step carries its own content, and the chosen design controls how those steps appear. Reloading clears review edits.

## 5. Verify and publish

The local build combines page examples, styles, artwork and interaction code into one HTML file. It also embeds a read-only gallery for viewers that disable JavaScript. The [published file](index.html) runs independently of the authoring workspace.

Before publishing, test keyboard navigation, narrow screens, long text and rapid design changes. Check that links stay attached to the right items, forms remain inactive and the original examples stay unchanged. Follow the [README](README.md) to update GitHub Pages and record each request in [PROMPTS.md](PROMPTS.md).
