This document is a place to collect all problems inherent to the current database *schema*.

Note problems due to missing constraints (due old code abusing nullability of field values) should not be documented in this document, but rather should be logged as an enhancement issue.

Currently the following problems can be listed:

1.  Payments are not first class

    This causes problems in payment management, invoice management, banking reconciliation, and much more.
2. AP/AP/GL tables splitting up unnecessary duplication causes a lot of headaches in reporting
1. The way things are split up gives us no real hard enforcement of referential integrity.

    Chris notes: We have partial enforcement but not what I think we need