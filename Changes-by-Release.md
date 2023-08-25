# Changes by release
## Table of Contents
- [2023](#2023)
    - [May 2023](#may-2023)
        - [Derived Table Additions and Changes](#05-2023-derived-table-additions-and-changes)
        - [Report Query Additions and Changes](#05-2023-report-query-additions-and-changes)
        - [Derived Table Additions and Changes](#05-2023-documentation-additions-and-changes)
    - [April 2023](#april-2023)
        - [Derived Table Additions and Changes](#04-2023-derived-table-additions-and-changes)
        - [Report Query Additions and Changes](#04-2023-report-query-additions-and-changes)
        - [Derived Table Additions and Changes](#04-2023-documentation-additions-and-changes)
    - [1.6.0](#160)
    - [1.5.0](#150)

2023 
--------------------

May 2023
--------------------

05-2023 Derived Table Additions and Changes 
--------------------

05-2023 Report Query Additions and Changes
--------------------

05-2023 Documentation Additions and Changes
--------------------

April 2023
--------------------

04-2023 Derived Table Additions and Changes 
--------------------
* Added comments to Metadb tables: po_lines_tags, invoice_lines_adjustments, invoice_lines_fund_distributions
* LDP1 table removed: invoice_transactions
* Metadb table removed: finance_po_inv_transactions
* Remove extra join from Metadb derived table instance_subjects, instance_notes, instance_series
* Breaking change: Updated column names in po_line_fund_distribution_transactions (changing letter case)
* Add sample script for loading LDP derived tables
* Fix po_lines columns in ldp_add_column.conf

04-2023 Report Query Additions and Changes
--------------------
* Only works as of Orchid: Report query to unpack subject lists [Example only]

04-2023 Documentation Additions and Changes
--------------------
* CHANGES.md removed
* PORTING.md removed
* CONTRIBUTING.md updated

1.6.0
--------------------
* __Breaking changes:__ created_location is renamed to bill_to,
  po_wf_status renamed to po_workflow_status,
  created_by renamed to created_by_user_name;
  __New fields added:__ manual, po_number_id, po_line_id, ship_to, pol_holdings_id, pol_location_source;
  Comments added;
  Updated to replace obsolete uses of json_extract_path_text().

* Ported new Metadb derived table "po_prod_ids" with comments.

* Fixed table names in po_organization.sql.

* Added new metadb deived table: po_organization with expanded column names:
  organization_id, organization_name, organization_code, ogranization_descriprtion
  from previously used org_id, org_code, org_name, org_description in LDP1.
  Added new field "is_vendor" to indicate if organization is a vendor.

* Due to a data structure change for series into 'array' that has changed how the data field "series" 
  needs to be extracted from the json data. 

* Due to a data structure change for subjects into 'array' that has changed how the data field "subject" needs to be extracted from the json data.

* Added item effective call number components (call number, suffix, prefix) in loans_items derived table.
  Comments added as well.

* Porting po_instance derived table to Metadb.

* corrected "hrid" to "item_hrid" for index

* Submitted changes for items_holdings_instances table:
  renamed: hrid to item_hrid, cal_number to holdings_call_number;
  added: holdings_hrid, instance_hrid, item_effective_call_number, 
         item_effective_call_number_prefix, item _effective_call_number_suffix
  created comments at the end.

* Added comments to metadb derived table po_line_vendor_reference_number.sql.

* Use `timestamptz` columns for data extracted from metadata
  `createdDate` fields.

* Updated LDP1 derived table `locations_service_points` to add
  documentation and remove unnecessary quotation marks and tabs.  Also
  ported to Metadb.
  
* Created report loans_and_renewals_counts_by_year.sql for metadb

* A new derived table for LDP1 and Metadb to show financial data.
    * `finance_funds_ext` for LDP1
    * `finance_funds` for Metadb

* Ported LDP1 derived table `requests_items` to Metadb

* Ported derived table `feesfines_accounts_actions` from LDP1.

* Added comments for public.po_order_invoice_relns

* Corrected table names in comments

* Added comments to po_lines_vendor_reference_numbers.sql

* Added comments to public.sql for public_po_lines table

* Ported derived table users_addresses from LDP1.

1.5.0
--------------------
* Additional columns added for po_lines_locations:
  pol_location_name and pol_location source to accomodate data structure change with adding holding_id field for po lines,
  Added comments to all columns for po_lines_locations.sql.

* New derived table for LDP1, `instance_administrative_notes`,
  extracts administrative notes from instance records.

* Columns `finance_funds.fund_type_id` and
  `finance_transactions.description` added to `ldp_add_columns.conf`.

* LDP1 derived table `requests_items` updated to replace obsolete uses
  of `json_extract_path_text()`

* Added encumbrance status to LDP1 derived table
  `finance_transaction_purchase_order`.

* Added comments to derived tables: `agreements_custom_property`,
  `licenses_license_ext`, `finance_transaction_purchase_order`,
  `po_line_fund_distribution_transactions`,
  `agreements_subscription_agreement`,
  `agreements_subscription_agreement_entitlement`,
  `po_acq_unit_ids`, `invoice_voucher_lines_fund_distributions`,
  `po_lines_eresource`, `po_lines_details_subscription`, `po_ongoing`,
  `po_lines_er_mat_type`, `po_lines_phys_mat_type`,
  `agreements_subscription_agreement_org_ext`,
  `finance_transaction_invoices`, `invoice_adjustments_ext`,
  `invoice_adjustments_in_addition_to`, `po_lines_cost`,
  `agreements_package_content_item`, `holdings_administrative_notes`,
  `po_lines_physical`.

* Fixed error "Column reference `res_name` is ambiguous" in report
  `erm_agreement_package_content_item_list`.

* Ported derived table `invoice_lines_adjustments` from LDP1.

* Updated report query `erm_agreement_cancellation_dates` with
  improvements and to support schema changes in the source data.

* Deleted derived table `finance_po_inv_transactions`.

* Additional columns added to `ldp_add_columns.conf`:
  `finance_funds.fund_type_id` and `finance_transactions.description`.

* Fixed data type of column `created_date` in derived table
  `po_instance`.

* Added column `holding_id` and related locations at PO line level for
  derived table `po_lines_eresource`.

* Fixed timestamp data types in derived table `item_ext`.

* Removed field `pol_phys_volumes_description` from derived table
  `po_lines_physical`.

* Removed duplicate column `holdings_record_id` from derived table
  `items_holdings_instances`.