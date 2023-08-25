# Finance queries
## General informations
### What does the FOLIO App Finance do?
FOLIO has an app called "Finance". Within the app, transactions are created that are assigned to a fiscal year, budget, ledger, fund and, if applicable, an expense class. In the various FOLIO apps, where financial data play a role, a UUID can be used to link to a specific transaction in the "Finance" module. 
### Currencies
Foreign currencies can be entered in the apps in FOLIO. These are converted into the set system currency in the Finance app transactions. The exchange rate can be generated automatically or entered manually.
### Transactions
The transactions from the FOLIO App Finance provide reliable data on the financial flows within FOLIO. You can also use the data from the different apps, but these may be inaccurate.

## Querying financial data from the FOLIO App Finance
### Query "Funds by fiscal year"
In FOLIO there is the possibility to use a fund over several fiscal years. This is the case, for example, when a Fiscal Year Rollover (FYRO) is to carry over the encumbrances into the new year. Because a fund is linked to a UUID and it remains the same after FYRO, the tables must be linked in a specific way.
```
SELECT
...
FROM
    folio_finance.fiscal_year
    LEFT JOIN folio_finance.budget    ON budget.fiscalyearid = fiscal_year.id
    LEFT JOIN folio_finance.fund      ON fund.id = budget.fundid
    LEFT JOIN folio_finance.fund_type ON fund_type.id = fund.fundtypeid
    LEFT JOIN folio_finance.ledger    ON ledger.id = fund.ledgerid;
```
Since this query occurs more frequently, the Reporting SIG has created a derived table for it.
### Query 2