# LiveMarkDownEditor Wiki

LiveMarkDownEditor is a **live** Markdown editor for Windows. You edit in a WYSIWYG surface —
formatting shows as formatting, never as raw `#` and `*` — while the file on disk stays plain
Markdown and updates live when it changes underneath you.

This wiki is the **user guide**: how to use each part of the app. For the feature list with pictures,
see the [README](https://github.com/317jamtay317/LiveMarkDownEditor#readme).

## User guide

Start here:

- **[Getting Started](Getting-Started)** — the window, your first document, saving
- **[Writing and Formatting](Writing-and-Formatting)** — headings, emphasis, lists, links, code
- **[Tables](Tables)** — inserting one, adding and removing rows and columns
- **[Diagrams](Diagrams)** — Mermaid diagrams and the Diagram Builder
- **[Files, Folders and Tabs](Files-Folders-and-Tabs)** — opening, pinning, the folder workspace
- **[Finding and Navigating](Finding-and-Navigating)** — find and replace, the outline, folding
- **[Panels and Layout](Panels-and-Layout)** — docking, auto-hide, and the source panel
- **[Live Updates and Conflicts](Live-Updates-and-Conflicts)** — what happens when the file changes
- **[Pages, Printing and Export](Pages-Printing-and-Export)** — page setup, PDF, HTML, print
- **[Spell Check](Spell-Check)** — suggestions and your own dictionary
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** — the whole list

## Control reference

Reference documentation for the custom WPF controls the app is built from. This section is for
contributors; you do not need it to use the editor.

- [MarkdownRichEditor](MarkdownRichEditor)
- [PageView](PageView)
- [DocumentSheetBackdrop](DocumentSheetBackdrop)
- [PrintPreviewPages](PrintPreviewPages)
- [EditorGutter](EditorGutter)
- [SourceGutter](SourceGutter)
- [OutlinePanel](OutlinePanel)
- [FolderPanel](FolderPanel)
- [PanelHeader](PanelHeader)
- [PanelColumn](PanelColumn)
- [CommandBarPanel](CommandBarPanel)
- [CommandTip](CommandTip)
- [FindHighlightAdorner](FindHighlightAdorner)
- [SpellCheckAdorner](SpellCheckAdorner)
- [CodeShadingAdorner](CodeShadingAdorner)
- [ChangeHighlightAdorner](ChangeHighlightAdorner)
- [MermaidPreview](MermaidPreview)
- [MermaidDiagramView](MermaidDiagramView)
- [DiagramCanvas](DiagramCanvas)
- [VideoPlayerView](VideoPlayerView)

> **Note on the source of truth.** The domain's authoritative documents —
> [UbiquitousLanguage](https://github.com/317jamtay317/LiveMarkDownEditor/blob/main/docs/UbiquitousLanguage.md)
> and [Invariants](https://github.com/317jamtay317/LiveMarkDownEditor/blob/main/docs/Invariants.md)
> — live in the repository under `docs/`, not here.
