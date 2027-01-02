# Troubleshooting XML File Reader

[Overview](../README.md) · [User guide](guide.md) · [Get help](../SUPPORT.md)

## Why is the tree paused?

When a change breaks the XML, **Source** stays editable. The last valid tree may stay visible with **Tree view paused**. You cannot edit that snapshot. A document that starts out invalid may have no tree yet.

Check the reported line and column when available. Look just before the reported position for an unclosed tag, a missing quote or a bare `&`. Once the source parses again, the tree updates. [Try a broken example](../examples/README.md#repair-a-missing-end-tag).

## Can I open a file with a DOCTYPE?

This version rejects documents with a DOCTYPE declaration and does not resolve external entities. If you control the export, ask for a self-contained copy without a DTD. Simply deleting the declaration may break entity references.

## Can I use XML File Reader as an XSD validator?

The editor checks whether it can parse the XML. A **Valid XML** indicator does not establish that the document follows a particular schema or business rule. SVG, XSLT and other XML formats are inspected as markup.

## How large can my file be?

A 10 MiB document with a long text value was tested on Windows. Performance depends on your machine and document structure. Very long lines may appear in sections.

The editor rejects local files larger than **50 MiB**, including files you drag into the editor. A file close to that threshold can grow beyond it after editing or formatting. Its downloaded copy may then be too large to reopen. Keep the original and allow room for changes.

A reconstructed DOM copy has a separate limit of 16,777,216 UTF-16 code units, not bytes. Chrome has to load the page and make its content available before the extension can read it. If that fails, use the local file.

## Why did a price search find the wrong product?

Multiple products can share a price. Search by an identifier such as `BLUE-M` first, then edit the price under that product. For an exact tag or escaped character sequence, switch the search filter to **Source**.

## Why did my shortcut open DevTools?

Chrome can use **Ctrl + Shift + C** for its element inspector. To copy an entire XML node, right-click the row or use **Shift + F10** and choose **Copy XML**. In the tree, **Ctrl / ⌘ + C** copies the value when available.

## Why does the editor offer UTF-8?

The original encoding may be unable to represent a new character. For example, a legacy single-byte encoding may not support an emoji. Cancel to review your change, or confirm UTF-8 and check that the receiving system accepts it.

The editor supports writing UTF-8, UTF-16LE, UTF-16BE, Windows-1251 and ISO-8859-1. A file that can be read in another encoding may need to be exported as UTF-8.

## Why am I still warned about unsaved edits?

Chrome can start a download even if you later cancel it. [Verify the saved file](guide.md#download-and-verify-a-copy) to confirm that its bytes match the current version. If you edited the document after downloading, save a fresh copy first.

## Can I recover a draft after closing the tab?

No. Documents and edits stay in memory only while the editor is open. A confirmed reload starts empty. Chrome may warn before leaving with unverified changes, including unfinished input. A crash, an update or a lack of prior interaction can prevent that warning. Cancel to keep working or [download and verify a copy](guide.md#download-and-verify-a-copy) before leaving.

## What should I do before an update?

Finish pending edits in every tab. Choose **Download**, save a separate file and use **Verify copy…**. Only then close the editor. Chrome can close editor tabs when you reload or replace an unpacked extension. Reopen the saved files after the update. Keep verified copies during normal use too. Never rely on an update preserving unsaved work.

## Why did the browser contact the website?

New installations can check the guide automatically before you choose whether to process XML. This can send your IP address and request headers to the site operator and MassiveGRID. Updates do not open the guide. See [Network access and sharing](../PRIVACY.md#network-access-and-sharing). Use **Offline guide** in the popup before deciding, after declining or after saving your choice. If Chrome cannot save consent and the button disappears, reopen the popup. Chrome can retry the original navigation or follow a redirect. A missing guide does not prevent local editing. If extension storage is blocked, the guide may be skipped to avoid repeated opening.

## Why is the editor in English?

Chrome can display a localized extension name and summary. The editor and guide use English.

## Can I use the editor offline?

Yes. Open a file on your computer, paste XML or create a document. Access to an online feed, GitHub support or other websites may require a connection. See [what is stored locally](../PRIVACY.md).

Still stuck? [Report a problem with a small, invented example](../SUPPORT.md).
