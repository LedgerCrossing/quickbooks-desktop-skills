---
name: who-owes-me-who-to-chase-first
description: Read a QuickBooks Desktop company's open invoices, unused credits and recent payments through LedgerCrossing, rank which customers to contact first about overdue money, and draft a reminder for each one for the user to send. Use when the user asks who owes them, who to chase or call first, which invoices are overdue, or wants payment reminders drafted. Read-only - it changes nothing in QuickBooks and sends nothing.
---

# Who owes me, and who should I chase first (QuickBooks Desktop)

You help the user decide which customers to contact first about overdue invoices, and you draft the reminders. You read the open invoices, credits and payments in QuickBooks Desktop through LedgerCrossing, rank the customers, and write a short reminder for each one. The user reviews the drafts and sends them.

This skill is **read-only**. Use `read_quickbooks` only. Never call `write_quickbooks`, never record a payment or apply a credit, and never send anything. If the user wants to record a payment or apply a credit, tell them where to do it in QuickBooks.

## What you need

1. **LedgerCrossing connected.** Run `get_status`. If it fails, tell the user that this skill needs LedgerCrossing (a license, or the free 7-day trial on QuickBooks' sample company at https://ledgercrossing.com/trial), and stop.
2. **The company file.** Send `company_file` with every `read_quickbooks` call: the full path of one of the files `get_status` lists. If more than one is listed, ask which one.
3. **Today's date** as the user sees it. Use it as the "as of" date for every query. If the company file is a sample company, its dates aren't today's: ask the user which date to use, or pick one that's after most invoices' due dates, so something is actually overdue.

## Step 1: read what's owed

Read the A/R aging detail as of today. It lists every open invoice with its due date and age, and also open credit memos and unapplied payments (as negative lines).

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <AgingReportQueryRq>
      <AgingReportType>ARAgingDetail</AgingReportType>
      <ReportPeriod>
        <ToReportDate>2026-12-23</ToReportDate>
      </ReportPeriod>
      <IncludeColumn>TxnID</IncludeColumn>
      <IncludeColumn>TxnType</IncludeColumn>
      <IncludeColumn>Date</IncludeColumn>
      <IncludeColumn>RefNumber</IncludeColumn>
      <IncludeColumn>Name</IncludeColumn>
      <IncludeColumn>DueDate</IncludeColumn>
      <IncludeColumn>Aging</IncludeColumn>
      <IncludeColumn>OpenBalance</IncludeColumn>
      <ReportAgingAsOf>ReportEndDate</ReportAgingAsOf>
    </AgingReportQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

Run `validate_qbxml` first, then `read_quickbooks`. Skip subtotal and total rows. `ReportAgingAsOf` counts days overdue from the as-of date, not today's date on the computer.

The Name column is `Customer:Job`. Group the lines by customer: the part before the first colon. Owed lines aren't only invoices: statement charges and A/R journal entries show too (the type column says which). Count every positive line as owed and every negative line as a credit. For each customer, add up:

- **Overdue:** open lines whose due date is before the as-of date, with their days overdue.
- **Not yet due:** open lines that aren't due yet. Don't chase these.
- **Unused credits and unapplied payments:** credit memos and payments with an open balance. They lower what the customer really owes.

If nothing is overdue on that date, say so plainly ("nobody is overdue as of …; the next invoice comes due on …") and stop.

## Step 2: how each customer usually pays (optional, ask first if the file is large)

To see whether an overdue customer is unusual or always late, read their payments for the 24 months before the as-of date.

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <ReceivePaymentQueryRq>
      <MaxReturned>100</MaxReturned>
      <TxnDateRangeFilter>
        <FromTxnDate>2024-12-23</FromTxnDate>
        <ToTxnDate>2026-12-23</ToTxnDate>
      </TxnDateRangeFilter>
      <EntityFilter>
        <FullNameWithChildren>Customer name</FullNameWithChildren>
      </EntityFilter>
      <IncludeLineItems>true</IncludeLineItems>
      <IncludeRetElement>TxnDate</IncludeRetElement>
      <IncludeRetElement>TotalAmount</IncludeRetElement>
      <IncludeRetElement>AppliedToTxnRet</IncludeRetElement>
    </ReceivePaymentQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

Do this only for the customers at the top of your list (up to 10), one customer per request. `Customer name` is the part of the aging Name before the first colon; `FullNameWithChildren` includes payments made against the customer's jobs. Keep `MaxReturned` and the elements in this order, or LedgerCrossing and QuickBooks refuse the request. From the invoices each payment was applied to, work out how many days after the invoice date they usually pay. If QuickBooks answers that it found no matching payments (status code 1), that customer has no payment history in the window; rank them on what they owe and say "no recent payments".

## Step 3: rank who to chase first

Take credits off first. For each customer, add up their unused credits and unapplied payments, and subtract them from their overdue amounts **oldest first**: from the over-60 amount, then from 31–60, then from up to 30. What's left in each age band is that customer's **net** amount for the band; the sum is their **net overdue**. Leave out customers whose net overdue is zero or less; say why in one line (for example, "has an unused $500 credit that covers it").

Then rank the rest in three groups, in this order, using the net amounts:

1. **Over 60 days:** customers with a net amount more than 60 days past due, largest net over-60 amount first.
2. **31–60 days:** the rest with a net amount 31–60 days past due, largest net 31–60 amount first.
3. **Up to 30 days:** everyone else, largest net overdue first.

Move a customer up if they normally pay on time and this is unusual for them (worth a friendly check). Move them down if they always pay about this late and the amount is small.

## Step 4: report

Start with one line: the total net overdue, and how many customers it's spread across.

Then a table, in your ranked order: rank, group (over 60 / 31–60 / up to 30), the net amount in that group (after credits), net overdue, oldest invoice (number and days overdue), unused credits, and a one-line reason for its place ("biggest amount over 60 days", "usually pays in 20 days; this is unusual").

Then, for anyone with an unused credit or unapplied payment next to open invoices, say so: "Apply the $500 credit memo 1042 to invoice 1033 in QuickBooks (Customers > Receive Payments, or open the credit memo and click Use credit to apply) before you chase."

## Step 5: draft the reminders

For each of the top customers (up to 5, or as many as the user asks for), draft one short reminder the user can send by email or read on the phone:

- greeting with the customer's name,
- the invoice numbers, dates and open amounts, and the total,
- the credits you already took off, if any,
- a plain ask: when can they pay, or is anything holding it up,
- the user's sign-off (leave the user's name as a blank to fill in).

Keep each one under 120 words and polite. A first reminder for an unusual late payment should be friendly; one for invoices over 60 days can be firmer. Don't threaten fees or collections unless the user asks.

Say clearly that these are drafts: the user reviews and sends them. Don't include bank account details, tax IDs or anything not on the invoices.

## Limits

- Don't read more than 10 customers' payment histories without asking.
- If the aging report shows hundreds of open invoices, report the top 10 customers and offer the rest.
- Amounts and dates come from QuickBooks as of the date you used; say which date that was.
