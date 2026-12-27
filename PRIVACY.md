# XML File Reader privacy policy

**Last updated December 27, 2026** · Applies to the XML File Reader extension for desktop Chrome, version 0.1.0.

XML File Reader lets you read, edit and export XML in your browser. The extension processes your documents on your device. It does not upload them to the developer, an analytics provider or another processing service. You can work with local files offline without an account.

## Information the extension uses

| Information | Purpose |
| --- | --- |
| Files you choose or drop, their names, contents and encoding | Open the document, build the tree, display the source and prepare a copy. |
| Text you paste, create, search for, replace or edit | Show and change the document locally. Clipboard text is read when you paste. Copy commands write the selected content to your system clipboard. |
| Active tab and document identifiers, page URL and accessible XML or text | Identify the intended page and open a separate editor tab when you use a page-related command. The URL is used locally to check that the source has not changed. |
| A downloaded file you select for verification | Compare the selected bytes locally with the last exported copy. |
| Display and editing preferences | Remember your theme, layout, indentation and other settings. |

The editor can display the document name in the tab title. Be mindful of this when sharing your screen.

## Browser permissions

- **activeTab** gives temporary access to the tab you invoke the extension on. Opening an editor from the popup can check the current page address to identify the source.
- **scripting** lets the extension check the active document and read accessible content when you request a page copy.
- **contextMenus** adds the command for opening the current page in the editor.

The extension does not request persistent access to all websites or permission to monitor your download history. It does not automatically open every XML page you visit.

## Local storage and deletion

The extension uses browser session storage and IndexedDB for temporary recovery. A record can contain the file name, original document, encoding, current edits, an unfinished field value, source type, verification state and identifiers that keep tabs separate. Reloading an open tab can restore this information.

Closing an editor tab triggers cleanup of its recovery data. After an interruption or a failed cleanup, records can remain until a later extension startup or cleanup pass. Recovery is temporary and may fail if browser storage is unavailable. Download work you want to keep before leaving the editor.

Preferences are stored locally across sessions. To remove the extension and its local settings, first save your work, then remove XML File Reader through Chrome’s extension manager. Files you downloaded and text you copied are under your control outside the extension. Delete those separately if needed.

## Optional usage metrics

**Allow anonymous usage metrics** is off by default under **Settings → Privacy**. This version has no external analytics service. Turning the option on allows local usage events such as opening a document, making an edit or starting a download. These may include a size range, elapsed time or an error category. The extension stores a start timestamp and a day marker locally to distinguish first and later use.

The events exclude document contents, filenames, URLs, clipboard text, search terms and raw error messages. Turning the option off removes the local timing markers. Editing works with the option off.

## Network access and sharing

- The extension does not sell personal data, use document contents for advertising or share your XML with third parties. It does not fetch external entities referenced by your XML.
- Opening a website in Chrome contacts that site. The extension normally reads the page Chrome already has. A separate **Request again** action is limited to a designated local test endpoint and requires confirmation.
- Visiting this repository or submitting feedback connects you to GitHub. GitHub handles those visits and submissions under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Public issues and their attachments are visible to others. The extension does not automatically attach your document to a report.

## Questions and changes

The maintainer is [LokkiMV](https://github.com/LokkiMV). For a general question about this policy, use [the privacy question form](https://github.com/LokkiMV/xml-file-reader-extension/issues/new?template=privacy-question.yml). Include only a general description. Do not post personal details, real documents, private links or credentials.

Changes to this policy will appear here with an updated date. [Return to XML File Reader](README.md).
