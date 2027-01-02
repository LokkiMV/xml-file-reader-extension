# XML File Reader changelog

[Overview](README.md) · [User guide](docs/guide.md) · [Report a problem](SUPPORT.md)

## 1.0.0.3 · Release candidate

- Localize the name and description for 24 locales. The editor remains in English.
- New installs can check our HTTPS guide before editor consent and can open it in the same background tab. This requires access to www.xmlfilereader.com. Review [network details](PRIVACY.md#network-access-and-sharing) before installing.
- Stop pending navigation on interaction and offer Offline guide from the popup without another check. Updates do not open the guide.

## 1.0.0 · Release candidate

- A local welcome tab shows how to pin the extension or try the sample catalog. Pinning is optional.

- Review local processing before opening a document. Decline, reconsider or withdraw in Settings → Privacy. When preferences are unavailable, consent applies to one tab.
- Work stays in the open tab’s memory. F5, closing, updating or a crash can discard changes. Chrome may skip its warning without prior interaction or on forced closure. Use Download and Verify copy before leaving. Verify again after any edit.
- Only an explicit page import checks the address and reads the whole accessible document. There is no repeat request or usage tracking.

- Open the guide, privacy policy and feedback forms from Quick guide.
- Use the node menu or Shift + F10 for Copy XML. Chrome can keep its inspector shortcuts.
- No new permissions. Download and verify edits before replacing an unpacked installation.

## 0.1.0 · Pre-release

This preview is in testing. It has not been published to the Chrome Web Store.

### Reading XML

- Open local files, drag and drop, paste text or start with a built-in catalog.
- Inspect a page that Chrome exposes as XML, including RSS feeds and sitemaps.
- Switch between Table and Outline, adjust the split view and follow the selected node in the source.
- Choose light, dark or system appearance.

### Editing and saving

- Search by structure or literal source, replace matches and undo a batch.
- Edit simple values in the tree or change markup in the source.
- Format on demand, repair invalid XML and use one undo history across both views.
- Download a separate copy and verify it against the current document.

### Current limits

- A page copy may differ from the original response. Open the saved file if encoding and original layout matter.
- Large documents can take longer to open, format or restore. See [file size guidance](docs/faq.md#how-large-can-my-file-be).
- Closing a tab removes its temporary draft. Download important work first.
- Chrome can reserve some keyboard shortcuts. Use the node menu for **Copy XML**.
