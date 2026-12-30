# XML File Reader privacy policy

**Last updated December 29, 2026** · Applies to the XML File Reader extension for desktop Chrome, version 1.0.0.

XML File Reader lets you read, edit and export XML in your browser. The extension processes your documents on your device. It does not upload them to the developer, an analytics provider or another processing service. You can work with local files offline without an account.

## Information the extension uses

| Information | Purpose |
| --- | --- |
| Files you choose or drop, their names, contents and encoding | Open the document, build the tree, display the source and prepare a copy. |
| Text you paste, create, search for, replace or edit | Show and change the document locally. Clipboard text is read when you paste. Copy commands write the selected content to your system clipboard. |
| Active tab and document identifiers, page URL and accessible XML or text | Identify the intended page and open a separate editor tab when you use a page-related command. The URL is used locally to check that the source has not changed. |
| A downloaded file you select for verification | Compare the selected bytes locally with the last exported copy. |
| Display and editing preferences | Remember your theme, layout, indentation and other settings. |

## Your choice

Review the notice before working with a document. Choose **Agree and continue** to allow local processing or **Decline** to stop. **Review choice** lets you reconsider. Withdraw in **Settings → Privacy** to pause access. Withdrawal does not erase work already open. Save a verified copy before leaving. A new version of the consent terms requires a new choice.

If preferences are unavailable, you can agree for the current editor tab only. When opening multiple files from that editor, each new tab needs its own agreement within one minute. Until then, the sending editor holds the file. A temporary local channel delivers it once to its intended editor. Declining, withdrawing, closing or timing out stops a pending transfer.

## Page access and browser permissions

Opening the popup or choosing **Open editor** does not check the page address or read the page. Chrome supplies tab and menu context when you invoke a menu command. If a saved choice cannot be confirmed, the command opens a local explanation. Return to the source and repeat the command after agreeing. No import starts automatically from that prompt.

- **activeTab** gives temporary access to the source tab for an explicit **Open Current Page** or context menu import. The extension checks the HTTP or HTTPS address and uses temporary tab and document identifiers to target that document. It does not read your browsing history.
- **scripting** runs packaged functions to check the source and read accessible text or reconstruct XML from the page. The copy can differ from the original. Changing the document, even at the same address, can stop the import.
- **contextMenus** adds a page and selection command that reads the whole accessible document, even if you select only part of it.

The extension does not repeat the page request, ask for permanent access to all sites or collect usage metrics.

## Retention and controls

The editor keeps file data, names, unfinished input, search terms, changes and undo history in memory. It does not write new recovery copies to the browser profile. Reloading, navigating away, closing a tab, an update or a crash can discard work. Chrome may omit warnings, especially without prior interaction or on forced closure. [Download and verify a separate copy](docs/guide.md#download-and-verify-a-copy) before leaving. A new edit requires a new check.

To avoid reopening the welcome page, the extension creates an empty cache named `reader-welcome` in the browser profile. It contains no requests, responses, documents, identifiers or timestamps. It is separate from your consent and can remain until Chrome clears extension data or you uninstall the extension.

The browser profile can retain interface preferences and the consent version across sessions. Withdraw to remove the saved choice. If storage blocks removal, save your work first and clear the extension’s local data using browser controls. Files you downloaded and clipboard history are managed separately by your browser or operating system.

Older builds may have left temporary documents in browser storage. Before updating, save and verify every open document. This version does not reopen those drafts. It attempts to remove the current tab’s old journal, obsolete metrics markers and the known legacy database. Live tabs, blocked connections or unavailable storage can delay or prevent cleanup. There is no guaranteed deletion time or secure erasure.

## Network access and sharing

Local editing works offline. On first installation the extension opens a local guide in a background tab without contacting a demo site. The guide checks whether the icon is on the toolbar to show the right instructions. It does not save or transmit that status. Viewing the guide does not grant consent. Visiting a separate website voluntarily may expose your IP address and request details to its host. Help, policy and support links open GitHub, which processes requests under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Public issues and attachments may be visible to anyone. Use invented examples only. The extension does not sell user data or send documents to the maintainer.

## Limited Use

XML File Reader complies with the Chrome Web Store User Data Policy, including its [Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use), when using or transferring information received from Google APIs. The extension uses page data only to open and work with the document you request. It does not provide that data to people for review or use it for advertising, credit scoring or lending decisions.

## Questions and changes

The maintainer is [LokkiMV](https://github.com/LokkiMV). For a general question about this policy, use [the privacy question form](https://github.com/LokkiMV/xml-file-reader-extension/issues/new?template=privacy-question.yml). Include only a general description. Do not post personal details, real documents, private links or credentials.

Changes to this policy will appear here with an updated date. [Return to XML File Reader](README.md).
