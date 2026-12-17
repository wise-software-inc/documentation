# Sales Tax Groups

Use the **Sales Tax** tab in **Company Setup** to create and maintain tax groups. A tax group contains one or more tax-rate components, each associated with a tax authority and a GL account. The **Combined Rate** in the group list summarizes the rates in the group.

> **Screenshot placeholder — Sales Tax tab:** Show the Sales Tax group list with Name, Combined Rate, Code, and Active columns, and the Add New action. Mask tax-group names, codes, rates, tax authorities, and account details.

## Create a tax group

1. Open **Company Setup** and select **Sales Tax**.
2. Select **Add New** to open the **Sales Tax Group** editor.
3. Enter a **Name** and optionally an **Abbreviation**. If the abbreviation is left blank, it defaults to the group name when saved.
4. Set **Is Active** as appropriate.
5. In **Tax Group Breakdown**, add a row for each component and enter its **Name**, **Tax Authority**, **GL Account**, and **Rate**.
6. Select **Save**.

A name and at least one rate greater than zero are required to save. The Rate column is displayed as a percentage; the group list shows the combined rate.

> **Screenshot placeholder — New Sales Tax Group:** Show the editor's Name, Is Active, Abbreviation, and Tax Group Breakdown fields, including Tax Authority, GL Account, Rate, and Save. Mask financial and organization-specific details.

## Edit a tax group

Select a group in the list to open its editor. Update the group name, abbreviation, active status, or tax-rate components, then select **Save**. Use **Close** to exit the editor without saving.

## Delete a tax group

Use the delete control on the tax group's row in the Sales Tax list. Deletion requires **Delete Settings** permission. A group that is still referenced by related records cannot be deleted; the application reports that it is in use. Consider deactivating a group instead when it should no longer be selected but must remain for existing records.

For **Default Site** and the **Tax Group** assigned to a company location, see [Company Locations](00-locations.md).
