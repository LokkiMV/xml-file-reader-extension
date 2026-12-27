# How to open and edit XML files in Chrome

[Overview](../README.md) · [Examples](../examples/README.md) · [Troubleshooting](faq.md) · [Support](../SUPPORT.md)

## Open an XML file

<img src="../images/popup.png" width="282" alt="The XML File Reader popup with Open XML File, Paste XML, Open Current Page, New Document and Try an example">

- **Open XML File** lets you choose a file from your computer. You can select several files in the popup to open each in a separate editor tab.
- **Drag and drop** a saved attachment onto the popup or editor.
- **Paste XML** accepts text you copied from an email, an API response or another document.
- **New Document** starts an empty editor. Try `<notes><note>First entry</note></notes>` in **Source**.
- **Try an example** opens a practice catalog. The [downloadable examples](../examples/README.md) use different data.

If the original encoding or spacing matters, start with the local file. Pasted text has already been decoded by another application.

## Read the tree

**Split view** shows Structure and Source together. Select a row to locate its markup, or move the cursor in the source to see which node contains it. For a narrow window, switch between **Tree only** and **Code only**.

**Table** separates names and values. Drag the divider to adjust the column widths. **Compact** brings short values closer to their names. With long, deeply nested keys, turn Compact off to follow the faint row lines across the table.

**Outline** puts the name, attributes and value on the same line. This makes it easy to compare repeated elements like products with different SKUs.

![Outline with a product SKU and a price in USD next to the corresponding XML source](../images/outline.png)

Right-click a node or use its **…** menu. **Copy Value** copies just the value when available. **Copy XML** copies the selected markup. If a node relies on namespace declarations on an ancestor, include those declarations when reusing the fragment elsewhere.

## Find and replace

1. Open **Find in XML**, enter your query and press **Enter**. Use **Shift + Enter** to go back.
2. Open the search filter. **Structure** searches parsed data. Narrow it to elements, attributes, attribute values, text, comments or CDATA. **Source** searches the literal XML.
3. Check the highlighted match and its parent. Choose **Replace** to reveal the replacement field.
4. Use **Replace all** only if every match should change. Check the count before confirming. One **Undo** reverses the batch.

For example, in [catalog.xml](../examples/catalog.xml) search for `Blue & White` in Structure. In Source, search for `Blue &amp; White`. Both point to the same shirt.

## Edit a value or branch

Double-click an editable value or select it and press **F2**. Press **Enter** to commit or **Esc** to cancel. The node menu also lets you rename, insert, duplicate or delete elements and add attributes.

For mixed content such as `<p>Read <b>this</b> first.</p>`, edit in **Source** to keep the text and tags in the right order. The tree and source share one undo history.

## Format XML

Choose **Format** to indent a document. The adjacent menu offers two spaces, four spaces or a tab. Opening a document does not run Format.

Formatting can leave parts of the document unchanged to preserve text, CDATA or significant spaces. Use **Undo** to restore the previous layout. If parsing fails, [repair the XML](faq.md#why-is-the-tree-paused) first.

## Open an RSS feed or sitemap

With the feed open in Chrome, choose **Open Current Page** in the popup. You can also right-click the page and choose **Open Current Page in XML File Reader**. An editor tab opens separately. The URL can end in `/feed` instead of `.xml`.

Check the source label before relying on a page copy.

| Label | What you are editing |
| --- | --- |
| Decoded text | Text Chrome made available after decoding the response. |
| DOM copy | XML reconstructed from the visible document structure. The declaration, whitespace and original encoding may differ. |

An HTML preview, a restricted page or a browser download may not expose XML. Save the original file and open it locally, or paste the text. [Practice with a feed and a sitemap](../examples/README.md).

## Download and verify a copy

1. Choose **Download** or use **Download options** to pick **Download as…** or **Download as UTF-8**. Save under a different name from the original.
2. After Chrome finishes saving, choose **Verify copy…** in the notification. If it has disappeared, open **Download options → Verify downloaded copy…**.
3. Select the file you just saved. The editor compares its bytes with the latest download and checks that the document is still current.

**Download started** means Chrome received the request. If you cancel the save dialog, download again. **Modified** can remain after verification because the copy still differs from the original. A later edit needs a new download and verification.

## Keyboard shortcuts

Use **Ctrl** on Windows and Linux or **⌘** on macOS. Chrome or your operating system may reserve a shortcut. In that case, use the matching button or node menu.

| Action | Keys |
| --- | --- |
| Open a file | Ctrl / ⌘ + O |
| Find in XML | Ctrl / ⌘ + F |
| Next or previous match | Enter / Shift + Enter |
| Move through the tree | Arrow keys |
| Edit a value / cancel | F2 / Esc |
| Open the node menu | Shift + F10 |
| Copy a value with the tree focused | Ctrl / ⌘ + C |
| Copy the whole node | Shift + F10, then **Copy XML** |
| Undo / redo | Ctrl / ⌘ + Z / Ctrl / ⌘ + Shift + Z |
| Format | Alt / Option + Shift + F |
| Download a copy | Ctrl / ⌘ + S |

[Common questions](faq.md) · [Privacy policy](../PRIVACY.md)
