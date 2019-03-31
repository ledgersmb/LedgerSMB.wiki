# Introduction

In LedgerSMB versions 1.3+, there's improved bank reconciliation functionality. This functionality depends on a working import function for bank statements. Additionally, it depends on all transactions having been entered before the reconciliation starts -- or that additional transactions get entered during reconciliation. However, many users have indicated that the process of entering all transactions and payments is a labour intensive process which could do with automation support.

From discussion it seems that basic components of a workflow to import transactions are in place or should have been in place in LedgerSMB:

1. Parsing bank statements into "meaningful transaction data"
2. Matching the transaction data with existing payments
3. Matching remaining transactions with remaining open items to generate payments

(2) is in place for the bank reconciliation. The bank reconciliation functionality is probably under-utilized, as (1) is available only as custom code (for which there's very little documentation), very few installations are likely to use this functionality. (3) is new functionality that needs to be realized completely.


# Infrastructure to extract bank statement data

As a generic implementation for step (1) is missing at the moment, the first step is to draft a design filling this gap. The input should be translated by a parser to output to be used by steps (2) and (3) to reconcile and/or create transactions. (Note that creating transactions is more demanding than "just" reconciling -- as such, more output is required than is currently the case.)

A parser will transform the input(s) according to the definitions below. A parser-instance will be defined for a "format"; a format being a type of input (CSV, XML, ...) _including_ its associated configuration.

## Configuration

Each (bank)account will be associated with least one parser-instance (=parser+configuration).

## Parser output

The parser transforms the input (file or stream) into an array of hashes with the following keys:

 - amount (negative for debit/positive for credit)
 - currency
 - book date
 - value date
 - description
 - bank account of the counterparty
 - 'id's provided by a payment processor

## Parser input

The parser is provided the following data upon input:

 - bank account number as filter
 - file or handle/stream to read from (or an array thereof)

## Default implementations

Most users will be greatly facilitated by having a CSV/TXT/TAB separated parser. Looking a bit more into the future, a large ISO-20022 migration is upcoming for SWIFT (payment) processing. As such, it's likely the ISO-20022 format will make the application future proof. As much less configuration is likely to be required (due to the standardized format), supporting this format will simplify setup for users.

### CSV parser configuration

The CSV parser will support the following configuration items:

 - field_separator: "\t", ",", ";", ...
 - decimal_separator: '.', ","
 - thousands_separator: ",", '.'
 - has_headers: true/false
 - column_names: [ 'col_1', 'col_2', 'amount', ...]
 - debit_credit_indicator: '', { 'debit': 'DT', 'credit': 'CR' }
 - column_map: { ... }

Note that the `column_names` configuration is only required when `has_headers` is false. Also note that the `debit_credit_indicator` isn't required when the `amount` output has the correct signs in the source data.

The column map serves to map the columns in the input (presumably provided by the headers in the source file) to the keys expected in the output.

### ISO-20022(xml) parser configuration

The XML parser will have the following configuration items:

 - XPath mapping of the fields in the XML to the output fields
 - debit_credit_indicator: '', { 'debit': 'DT', 'credit': 'CR' }

## `amount` post-processing

Based on the configuration of the parser, post-process the input stream to correct the sign of the `amount` value.


# Matching transaction data with existing payments

... Most of this topic already works as part of the reconciliation implemented. More documentation and a bit of configuration (for flexibility) is required, but remains to be specified ...


# Matching remaining transactions with open items to generate payments

TODO