# XML File Reader

**An XML viewer and editor for desktop Chrome.** Find a product by SKU, check its price against the source and download a corrected copy. You can work offline. The extension processes your XML on your device.

[Quick start](#try-it-with-a-sample-catalog) · [User guide](docs/guide.md) · [Troubleshooting](docs/faq.md) · [Privacy](PRIVACY.md) · [Support](SUPPORT.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/editor-dark.png">
  <img src="images/editor-light.png" alt="XML File Reader in split view. The selected Trail Backpack price of 89.00 in the tree is highlighted on line 6 of the XML source.">
</picture>

**Availability** · Version 1.0.0.3 is a release candidate. This repository hosts the documentation, sample files and support forms. The extension is not yet available in the Chrome Web Store. Its name and description are available in 24 languages and regional variants. The editor is in English.

## Try it with a sample catalog

On first install, Chrome may automatically check the online guide before you make a local processing choice. This can send your IP address and request headers to the site operator and our host, MassiveGRID. When available, the guide opens at https://www.xmlfilereader.com/demo/. Offline, the built-in guide offers the same steps. If loading fails, choose **Offline guide** in the popup. Pinning is optional. See [Network access and sharing](PRIVACY.md#network-access-and-sharing).

Open XML File Reader from the Extensions menu or toolbar. Review the local processing notice and choose **Agree and continue** if you agree. In the popup, choose **Try an example**. The screenshot above shows the first product in that catalog.

1. Type `TR-001` in **Find in XML** and press **Enter**. Check that the product is the Trail Backpack.
2. Double-click its **price** value, change `89.00` to `94.00` and press **Enter**. The currency should still read `USD`.
3. Check the second product. The Insulated Bottle should still cost `32.50`.
4. Choose **Download**, then **Verify copy…** and select the file Chrome saved.

For your own data, choose **Open XML File**, drop a file into the editor or use **Paste XML**. No account is required to edit a document.

**Before reloading, closing or updating**, finish edits in each tab, [download and verify a separate copy](docs/guide.md#download-and-verify-a-copy). Your work stays in memory. A confirmed reload clears it. A crash or an update may give you no warning. [Session limits](docs/faq.md#can-i-recover-a-draft-after-closing-the-tab)

## What you can do

| Task | Where to start |
| --- | --- |
| Read an unfamiliar XML file | Expand the [Table or Outline view](docs/guide.md#read-the-tree) beside the source. |
| Find a tag, attribute or value | [Search the structure](docs/guide.md#find-and-replace) to follow matches into collapsed branches. |
| Copy a complete XML node | Right-click the node and choose **Copy XML** to include its attributes and children. |
| Format XML on one line | Use [Format](docs/guide.md#format-xml) to add indentation, then undo it if needed. |
| Repair a broken document | [Fix the source](docs/faq.md#why-is-the-tree-paused) while the last valid tree is paused. |
| Inspect an RSS feed or sitemap | [Open the current page](docs/guide.md#open-an-rss-feed-or-sitemap) or use a saved copy. |
| Keep the original file intact | [Download and verify a separate copy](docs/guide.md#download-and-verify-a-copy). |

## Practice without private data

Try the [two-product catalog](examples/catalog.xml), [RSS feed](examples/feed.xml) or [sitemap](examples/sitemap.xml). Each [walkthrough](examples/README.md) includes something to find and an expected result.

## Help and feedback

[Report a bug](https://github.com/LokkiMV/xml-file-reader-extension/issues/new?template=bug-report.yml) · [Suggest a feature](https://github.com/LokkiMV/xml-file-reader-extension/issues/new?template=feature-request.yml) · [Browse issues](https://github.com/LokkiMV/xml-file-reader-extension/issues) · [Changelog](CHANGELOG.md)

GitHub issues are public. Use the sample files or invented values when describing a problem. Keep private documents, personal information and access links out of reports.
