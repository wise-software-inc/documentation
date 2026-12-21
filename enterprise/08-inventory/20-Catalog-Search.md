# Wise Catalog Search User Guide

Use **Catalog Search** to find products in Wise's online catalog, review their details, and decide whether to create or update local inventory. For distributor-specific catalog synchronization, see [Vendor Catalog Sync](Vendor_Catalog_Sync.md).

## Search the Wise Catalog

1. Open the **Inventory** module.
2. Select **Catalog** on the Inventory app bar. This opens the **Catalog Search** window.
3. Enter a product name, manufacturer, manufacturer part number, or category in the search box. You can also choose a manufacturer in the optional manufacturer filter.
4. Press **Enter** or select the search button.
5. Review the **Online Catalog Items** results. The list shows product, manufacturer part number, manufacturer, status, replacement, and catalog category. Use **Previous** and **Next** to browse result pages.

![Catalog Search manufacturer filter selected to narrow online catalog results](https://wiselibrary.blob.core.windows.net/docs/Windows/Inventory_Catalog_Manufacturer_filter.png)


![Catalog Search results showing product search, online catalog items, product status, replacement details, and selection controls](https://wiselibrary.blob.core.windows.net/docs/Windows/Inventory_Catalog_Search.png)

The current screen allows a maximum of 50 selected catalog products at a time. Review the product's status and replacement information before deciding to add or update it. The current visible search form does not provide an exact UPC/GTIN search toggle.

## Review and process catalog selections

1. Select the checkbox beside each product you want to review, then select **Review**.
2. In **Review Catalog Selections**, select each product and inspect **Item Details**, including its manufacturer part number, status, and replacement information.
3. Review the match status and suggested action:
   - **No match** can be prepared for **Create**.
   - **One match found** can be prepared for **Update**.
   - **Multiple matches** requires you to choose the correct local inventory record before updating.
   - **Manufacturer not configured**, **Manufacturer mapping ambiguous**, **Missing part number**, or **Check failed** needs attention before processing. Use **Retry** for failed match checks when available, or ask an inventory administrator to resolve the manufacturer or inventory data.
4. Choose **Create**, **Update**, **Review**, or **Skip** for each selected product. Use **Skip** when you do not want that product processed.
5. For a new item, review the **New inventory defaults** and select the appropriate inventory type, category, unit type, season, and tax category. These defaults apply to new products in the batch.
6. For an update, confirm the selected local inventory match. Its **Existing inventory settings** are shown for reference; they are not editable in this review step.
7. Select **Process**. Review the confirmation counts and confirm only when you are ready to save.

![Review Catalog Selections list showing selected products, match status, suggested action, and processing controls](https://wiselibrary.blob.core.windows.net/docs/Windows/Inventory_Catalog_Review.png)

![Selected catalog product details with manufacturer part number, status, replacement information, and inventory match details](https://wiselibrary.blob.core.windows.net/docs/Windows/Inventory_Catalog_Details.png)

The inventory batch is saved atomically: if the batch is rejected, none of its changes are saved. Products left in **Review** or otherwise not ready are not included as ready creates or updates. Check each result message after processing and resolve rejected items before trying again.

## Troubleshooting

- **No products found:** check the search term and manufacturer filter, then try a broader keyword.
- **Search is denied:** catalog search requires the `Catalog.Read` permission. Ask an administrator to verify your access.
- **Manufacturer is not configured or ambiguous:** ask an inventory administrator to reconcile the manufacturer record before creating or matching inventory.
- **Product details could not be loaded:** retry by selecting/reviewing the product again. Do not process a product until its required details are available.
- **A product is marked obsolete or has a replacement:** review the status and replacement fields before creating or updating inventory.

**Catalog Management** in Inventory settings maintains a local cloud-catalog cache; it is separate from this online Catalog Search workflow. Vendor prices and costs are also handled through a separate vendor-cost workflow, not Catalog Search.
