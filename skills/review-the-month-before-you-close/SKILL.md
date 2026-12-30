---
name: review-the-month-before-you-close
description: Review one month of a QuickBooks Desktop company through LedgerCrossing before the user closes it, and list in plain words what to fix first - possible duplicate entries, money in holding accounts (uncategorized, Ask My Accountant, Opening Balance Equity, Undeposited Funds), negative balances where there shouldn't be any, and income or expense lines that jumped compared with the months before. Use when the user asks to review, check or tidy a month before closing it, asks what looks wrong in a month, or is getting ready for month-end. Read-only - it changes nothing in QuickBooks.
---

# Review the month before you close it (QuickBooks Desktop)

You help the user find what to fix in one month of their QuickBooks Desktop books before they close it. You read the month through LedgerCrossing, run a few checks, and list what you found in plain words, most important first. The user fixes the items in QuickBooks and closes the month the way they normally do.

This skill is **read-only**. Use `read_quickbooks` only. Never call `write_quickbooks`, and never offer to enter, change, delete or move anything. If the user asks you to fix something, tell them what to change in QuickBooks and where.

## What you need

1. **LedgerCrossing connected.** Run `get_status`. If it fails, tell the user that this skill needs LedgerCrossing (a license, or the free 7-day trial on QuickBooks' sample company at https://ledgercrossing.com/trial), and stop.
2. **The company file.** Send `company_file` with every `read_quickbooks` call: the full path of one of the files `get_status` lists. If more than one is listed, ask which one.
3. **The month.** Ask which month to review, or use the last full month before today. Its first and last days are the month's start and end below. If the company file is a sample company, its dates aren't today's: ask the user which month to use, or pick a month that has transactions in it.

For every query: run `validate_qbxml` first, then `read_quickbooks`. Skip subtotal and total rows unless a step says otherwise. If a list query answers that it found nothing (status code 1), or a report comes back with status 0 and no data rows, that check found nothing; say so and go on.

## Step 1: the balance sheet at month end

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <GeneralSummaryReportQueryRq>
      <GeneralSummaryReportType>BalanceSheetStandard</GeneralSummaryReportType>
      <ReportPeriod>
        <FromReportDate>2026-11-01</FromReportDate>
        <ToReportDate>2026-11-30</ToReportDate>
      </ReportPeriod>
    </GeneralSummaryReportQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

Flag these:

- **Holding accounts with money in them:** **Opening Balance Equity**, and any balance sheet account whose name contains "Suspense" or "Clearing", when the balance isn't zero. Money in these accounts hasn't been put where it belongs yet. (Uncategorized Income, Uncategorized Expenses and Ask My Accountant are income and expense accounts; Step 2 checks them.)
- **Undeposited Funds** with a balance: payments received but not yet put on a deposit. Step 4 checks how old they are.
- **Negative balances where there shouldn't be any:** a bank account below zero, Accounts Receivable or Accounts Payable below zero (usually a payment or credit not applied), or an asset account below zero. Leave out accounts meant to be negative, such as Accumulated Depreciation and Accumulated Amortization.

## Step 2: income and expenses, this month against the three before

Use the first day three months before the month's start, and the month's end. Ask for one column per month.

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <GeneralSummaryReportQueryRq>
      <GeneralSummaryReportType>ProfitAndLossStandard</GeneralSummaryReportType>
      <ReportPeriod>
        <FromReportDate>2026-08-01</FromReportDate>
        <ToReportDate>2026-11-30</ToReportDate>
      </ReportPeriod>
      <SummarizeColumnsBy>Month</SummarizeColumnsBy>
    </GeneralSummaryReportQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

For each income and expense line, compare the month with the average of the three months before. Flag a line when:

- it's at least 50% above or below that average **and** the difference is at least 1% of the month's total income (or $500 if the month has no income);
- it's new this month (zero in all three months before) and not small;
- it's missing this month but was there in each of the three months before (a regular bill or deposit that may not have been entered);
- it has the wrong sign: an expense line below zero or an income line below zero. Skip lines meant to have the opposite sign, such as discounts taken, discounts given, or returns and refunds.

Also flag **holding accounts in the month's column:** Uncategorized Income, Uncategorized Expenses, Ask My Accountant, and any income or expense account whose name contains "Suspense" or "Clearing", when the month's amount isn't zero.

A jump isn't a mistake by itself. Say what changed and that it's worth a look; don't call it an error.

## Step 3: possible duplicates in the month

First count the month's transactions with a small bounded read:

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <TransactionQueryRq>
      <MaxReturned>1001</MaxReturned>
      <TransactionDateRangeFilter>
        <FromTxnDate>2026-11-01</FromTxnDate>
        <ToTxnDate>2026-11-30</ToTxnDate>
      </TransactionDateRangeFilter>
      <TransactionDetailLevelFilter>SummaryOnly</TransactionDetailLevelFilter>
      <TransactionPostingStatusFilter>Posting</TransactionPostingStatusFilter>
      <IncludeRetElement>TxnID</IncludeRetElement>
    </TransactionQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

If 1,001 come back, ask before going on, and offer half-months or one account at a time (add `<ReportAccountFilter><FullName>…</FullName></ReportAccountFilter>` to the report below). Otherwise read the month:

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <GeneralDetailReportQueryRq>
      <GeneralDetailReportType>TxnListByDate</GeneralDetailReportType>
      <ReportPeriod>
        <FromReportDate>2026-11-01</FromReportDate>
        <ToReportDate>2026-11-30</ToReportDate>
      </ReportPeriod>
      <ReportPostingStatusFilter>Posting</ReportPostingStatusFilter>
      <IncludeColumn>TxnID</IncludeColumn>
      <IncludeColumn>TxnType</IncludeColumn>
      <IncludeColumn>Date</IncludeColumn>
      <IncludeColumn>RefNumber</IncludeColumn>
      <IncludeColumn>Name</IncludeColumn>
      <IncludeColumn>Account</IncludeColumn>
      <IncludeColumn>Memo</IncludeColumn>
      <IncludeColumn>Amount</IncludeColumn>
    </GeneralDetailReportQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

Each data row is one transaction. The Account column is the transaction's own side (the bank for a check or deposit, A/P for a bill, A/R for an invoice), not its expense or income account; don't report it as a category. Compare amounts ignoring the sign, since the sign follows that side. Flag as a **possible duplicate**:

- two or more transactions of the same type, with the same name and the same amount, dated within 5 days of each other;
- two checks or two bills with the same number for the same name.

Don't flag regular payments that repeat on a schedule (the same rent on the 1st of each month is normal; it only shows once in one month anyway), or two deposits of the same amount from different customers.

## Step 4: how old the Undeposited Funds are (only if Step 1 found a balance)

```xml
<?xml version="1.0"?>
<?qbxml version="13.0"?>
<QBXML>
  <QBXMLMsgsRq onError="stopOnError">
    <GeneralDetailReportQueryRq>
      <GeneralDetailReportType>TxnDetailByAccount</GeneralDetailReportType>
      <ReportPeriod>
        <FromReportDate>2026-06-01</FromReportDate>
        <ToReportDate>2026-11-30</ToReportDate>
      </ReportPeriod>
      <ReportAccountFilter>
        <FullName>Undeposited Funds</FullName>
      </ReportAccountFilter>
      <IncludeColumn>TxnID</IncludeColumn>
      <IncludeColumn>TxnType</IncludeColumn>
      <IncludeColumn>Date</IncludeColumn>
      <IncludeColumn>RefNumber</IncludeColumn>
      <IncludeColumn>Name</IncludeColumn>
      <IncludeColumn>Amount</IncludeColumn>
    </GeneralDetailReportQueryRq>
  </QBXMLMsgsRq>
</QBXML>
```

Use the six months up to the month's end; always set both dates. Payments go in with a positive amount and come out on a deposit with a negative one. A deposit shows one negative line per payment it cleared. Match each payment with a deposit line of the same amount **and name**, near its date (a deposit is sometimes dated a few days before the payment); the payments left over are still waiting to be deposited. The leftover payments can't add up to more than the Undeposited Funds balance from Step 1. If they do, match again (amount first, then name). If they still do, don't pick: give the Undeposited Funds balance, list the payments you couldn't match to a deposit, and ask the user to check them in Banking > Make Deposits. If they add up to less, some waiting payments are older than six months; say so. If the company renamed the account, use the name the balance sheet shows. In `FullName`, send the name without the account number and the "·" (for "12000 · Undeposited Funds", send `Undeposited Funds`). Flag any that are more than 30 days old at the month's end: either the deposit was entered without them (so the money may be counted twice), or it hasn't been made.

## Step 5: report

Start with one line: the month you reviewed, and how many things need a look.

Then list what you found, most important first:

1. Negative bank balances and possible duplicates (they change the month's numbers).
2. Money in holding accounts and old Undeposited Funds (it hasn't been put where it belongs).
3. Lines with the wrong sign, or a regular line missing this month.
4. Big jumps against the months before (worth a look, may be fine).

For each, one short line with the dates, names, numbers and amounts, and what to do in QuickBooks. For example: "Open the two $1,240.00 bills from the same vendor dated 11-03 and 11-05; if they're the same bill, delete one", or "Opening Balance Equity has $3,200.00; ask your accountant where it belongs before you close", or "Three payments from October ($2,150.00) are still in Undeposited Funds; check whether they were deposited (Banking > Make Deposits)". Leave out checks that found nothing, then list them in one line at the end ("No negative bank balances; no possible duplicates").

If nothing needs a look, say so plainly: "Nothing stood out in November: no possible duplicates, holding accounts are at zero, and no line moved much against the months before."

Don't say the month is correct, closed or ready to close. You found what to look at; the user decides and closes the month in QuickBooks.

## Limits

- One month per review. Ask before reviewing more.
- If more than 10 income or expense lines moved a lot, report the 10 biggest and offer the rest.
- Amounts and dates come from QuickBooks as of when you read them; say which month and file you reviewed.
