# Sample XML files

[XML File Reader](../README.md) · [User guide](../docs/guide.md)

Open a file below and use GitHub’s **Download raw file** button. Drop the downloaded file into XML File Reader. You can also copy the raw text and choose **Paste XML**. All three examples use invented data.

## Change one of two identical prices

Open [catalog.xml](catalog.xml). Both shirts cost €24.95. Only the blue shirt is on sale.

1. Search for `BLUE-M` and press **Enter**. Check the parent product and its size.
2. Double-click that product’s price, enter `19.95` and press **Enter**.
3. Download the copy and open it again.

**Check** that `RED-M` still costs `24.95`, `BLUE-M` now costs `19.95` and both prices still use `EUR`. A global replacement of `24.95` would have changed both products.

## Copy one RSS item

Open [feed.xml](feed.xml), search for `walk-02` and select the enclosing `item`. Right-click it and choose **Copy XML**. Paste it into a new editor tab.

**Check** that you have one item titled *Through the pines*, its link and its GUID. The other walk and the channel description should be absent.

## Match a sitemap entry to its date

Open [sitemap.xml](sitemap.xml) and search for `/notes/pines`. Expand the surrounding `url` element.

**Check** that its `lastmod` is `2026-07-12`. The date `2026-03-04` belongs to the river walk.

## Repair a missing end tag

Choose **Paste XML** and paste this deliberately incomplete example.

```xml
<item><title>Field Notes</item>
```

In **Source**, insert `</title>` immediately before `</item>`. Once the XML is valid, the tree should show an `item` containing a single `title` with the value *Field Notes*.
