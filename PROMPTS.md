# Ariviti component library — prompt summary

**Prepared for management review · Updated 25 December 2026**

This document restates the project requests in chronological order. The wording has been edited for clarity. Earlier requests are included to show how the scope changed.

## Consolidated prompt

Build an interactive HTML component library that lets stakeholders see how the marketing team’s proposed website would look on Ariviti’s corporate site. Review every page of the shared marketing prototype, the production website and the Admin Console.

Group components by what they do. When several pages present the same kind of content in different ways, create one reusable component with selectable designs. Preserve Ariviti’s typography, colours, branding and spacing. Use realistic page content and a full-width preview.

Provide two ways to browse the library. **Components** should show where each component appears. **Pages** should show the components on a selected page in order, one at a time. Let users collapse the sidebar for a wider preview. Offer **Ariviti** and **Compare** views so stakeholders can review the proposed implementation alone or alongside the marketing original.

Give each component a **Configure** panel modelled on the Admin Console. Place a single **Design** dropdown under **Layout** wherever multiple designs are available. Use **Content** for component-level text and shared formatting. Use **Items** to add, edit, reorder and remove individual entries. Keep controls for alignment, images, graphics and component-specific settings. Apply changes immediately and preserve the content when users switch designs.

Identify where an existing Admin Console template can support a proposal, where it needs an extension and where a new component may be necessary. Demonstrate the approach in HTML first and document the reuse principle for future development.

## Requests in chronological order

### 1. Analyse the marketing prototype and build the library

Review all marketing pages to identify recurring components, layout patterns and visual variations. Use the production website as the brand reference and the Admin Console as the editing reference. Retain tab-based navigation, provide full-width previews and support live configuration. Let the designs found during the review determine the component count.

### 2. Fix the preview and reduce duplication

Investigate why the HTML displays code instead of the interactive preview. Consolidate similar components and give each one enough configuration options to support several designs.

### 3. Broaden coverage

At this stage, include at least 20 components to demonstrate the breadth of the marketing proposals.

### 4. Simplify navigation and explain feasibility

Replace the overlapping categories and filters with **Components** and **Pages**. Make it clear which page contains the selected component and how it would look on Ariviti. Remove the standalone Marketing view, retain the original in Compare and move layout controls into Configure. Add a collapsible sidebar and explain how each proposal fits the current system.

### 5. Show one component at a time

When a user selects a page, display one component at a time. Let the user move through the page in order and compare the same component in both views.

### 6. Trial a narrower review focused on new work

Temporarily limit the library to proposed additions that the existing website does not already support. List only pages that need those additions. Keep the sidebar open until the user closes it manually.

### 7. Restore the previous version

Undo the narrower review and restore the broader component library, page coverage and previous sidebar behaviour. This reverses the changes requested in step 6.

### 8. Combine timelines and processes

Use one ordered set of steps for hiring stages, fraud reporting instructions, numbered sequences and other process designs. Let users switch between the Careers, Fraud Alert and Layout Gallery presentations without re-entering the steps. Preserve titles, descriptions, labels and order. Apply the same principle in future development.

### 9. Extend reuse to other components

Apply the same design-selection approach to introductions, cards, panels and directories wherever they share a content structure. Allow the component count to decrease as duplicate functionality is consolidated.

### 10. Make design selection part of configuration

Move the Design dropdown into Configure so each use of a component can have its own presentation. Keep the underlying content editable and preserve it when the design changes.

### 11. Replace Arrangement with Design

Remove the separate Arrangement control. Put **Design** in its place under **Configure → Layout** and offer meaningful choices across all applicable components. Keep spacing, alignment and other detailed settings available.

### 12. Separate shared formatting from individual item editing

Avoid showing the same editable text in both Content and Items. Let editors format a text category once in Content. For example, choosing Bold for headings should update every heading in the selected component, including headings on items added later. Provide a **+ Add item** button in Items for repeatable content. New entries should be independently editable and inherit the component’s formatting.

### 13. Prepare the library for GitHub Pages

Create a publication folder with the standalone HTML, a README and the project prompts. Explain how the local source files support the published design.

### 14. Establish a GitHub workflow

Clone the component library repository. For future updates, pull main, synchronize the local HTML export, then commit and push the reviewed changes.

### 15. Synchronize the library

Pull the latest repository changes and integrate pending work into main.

### 16. Consolidate documentation and explain the design

Keep PROMPTS.md as the single request history and update it after each prompt. Retire obsolete review materials and their references. Document how the design was created and publish the guide with the library.

### 17. Show only proposed designs

Open every page example in a proposed design. Keep existing marketing layouts out of the design choices and update the HTML on GitHub.

### 18. Update the prompt log

Include the design change in the prompt history alongside the HTML update.

### 19. Review archived files

Check the purpose of the offline review package and five-component backup. Remove only archives that no longer serve a purpose.

### 19. Share reference links

Add reference.txt to GitHub so reviewers can find the public design references.

### 20. Restore the Bento grid

Match the Layout Gallery Bento design in Product Engineering and other Bento examples. Keep the change local and uncommitted.

### 21. Commit and push the library

Commit the pending component library changes and push them to the library repository.

## Final review example

Open the Careers hiring process. In **Content**, make all headings bold. In **Items**, select **+ Add item**, enter a step title and move the step to a different position. Confirm that the new title inherits the same formatting as the existing titles. Under **Configure → Layout → Design**, switch to Numbered cards and then to Numbered sequence. The edited title, formatting and step order should remain intact. In **Compare**, the marketing original should remain unchanged.

The current HTML prototype groups 70 source designs from 51 pages into 16 reusable component families. The earlier 20-component target was superseded by the later request to consolidate shared functionality. These counts describe the prototype and do not represent a commitment to build 16 new CMS components.
