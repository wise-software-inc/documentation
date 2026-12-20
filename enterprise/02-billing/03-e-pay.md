# E-Pay

Use **E-Pay** (Suggested Payments) in the customer's Billing workspace to review bank-observed Zelle, Venmo, and possible peer-to-peer (P2P) transactions, including unmatched candidates. The E-Pay tab is available when Banking is enabled for the organization; in that case, it appears in place of the Invoices tab.

E-Pay applies a selected payment in BillingAPI. It does **not** initiate a bank transfer or send money. To connect or map bank accounts, see [Connect and map bank accounts in Banking](../00-accounting/17-banking.md#connect-and-map-bank-accounts).

> **Screenshot placeholder — E-Pay candidate review:** Show the E-Pay tab with the candidate grid, one selected candidate, its application status, and the Apply payment button. Mask customer and counterparty names, account names, transaction IDs, and amounts.

## Review payment candidates

1. Open Billing for the customer whose payment candidates you want to review.
2. Select **E-Pay**. The candidate list loads when you first open E-Pay and reloads when the selected customer changes.
3. Review the candidates in the grid. It shows the transaction **Date**, bank **Account**, **Transaction ID**, **Description**, **Counterparty**, **Candidate type**, **Matched evidence**, **Direction**, **Amount**, and **Application** status.
4. To reload the candidates, select **Refresh**. If the list is empty after it finishes loading, the screen displays **No transactions found**.

The grid can include unmatched candidates. Review the transaction details and matched evidence before applying a payment. **Apply payment** is enabled only when a candidate is selected, the selected customer is available, and the candidate is eligible to apply.

## Apply a payment

1. Confirm the selected customer is the customer for whom the bank transaction should be recorded.
2. Select the matching candidate row and review its account, transaction ID, counterparty, direction, amount, evidence, and application status.
3. Select **Apply payment**. This records the payment application in BillingAPI; it does not move money or initiate a transfer.
4. Review the status message. A successful application reports the Billing payment and customer-account credit details, and the candidate list refreshes. If BillingAPI rejects the application, the screen displays an error.

If the screen reports that the BillingAPI outcome is uncertain, retry only that candidate's saved request. Do not apply a different candidate as a substitute for an unresolved transaction.

## Troubleshooting

- **E-Pay is not available:** The tab appears only when Banking is enabled for the organization. Contact an administrator if it should be available.
- **No candidates appear:** Confirm the correct customer is selected and use **Refresh**. Check any load error displayed below the grid.
- **Apply payment is disabled:** Select a candidate and confirm the correct customer is open. The candidate must also be eligible for application.
