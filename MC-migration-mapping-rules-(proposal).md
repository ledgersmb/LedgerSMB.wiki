# acc_trans amounts

Mapping of 'amount' field from pre-MC to post-MC `acc_trans` table


|  fx trans | fx ind | fx gain/loss acc | target   | description |
|-----------|--------|------------------|----------|-------------|
|     n     |   n/a  |   n/a            | tc + bc  |             |
|     y     |    t   |    n             | tc       |             |
|     y     |    f   |    n             | bc       |             |
|     y     |    f   |    y             | bc       | fx gain/loss adjustments post with an `f` fx_transaction instead of `t` ; this line compensates that  |
|     y     |    f   |    y             | ERROR    |             |

Columns:
* fx trans: transaction currency (curr field of ar, ap or gl tables) != default currency
* fx ind: acc_trans.fx_transaction field value
* fx gain/loss acc: `account.id` equals `fxgain_accno_id` or `fxloss_accno_id` from `defaults` table
* target: the target can be amount_tc (tc, transaction currency), amount_bc (bc, 'base' currency = functional/default currency), both of these or the mapping hits an undefined case, ERROR


## description of how the current schema works

The text below should provide some context for the mapping table above.

(from the #ledgersmb chat channel)

lets say that I have a foreign currency transaction where I buy a service from you in gbp. the value of the gbp transaction is 100 and the gbp/eur rate is 1.5; then the value of the transaction is 150 in EUR.
in order to record that transaction, LSMB generates 2 rows, with GBP being the currency in the AP table's record for the transaction.

| trans_id | account | amount | fx_transaction |
|----|----|---|---|
|   12  |   AP |   100  |   f   |
|   12  |   AP |     50  |   t   |

### Applying the mapping rules above

| trans_id | account | amount_bc | curr | amount_tc |
|----|----|---|---|---|
|   12  |   AP |   100  |  GBP |  100  |
|   12  |   AP |     50  |  GBP |   0   |

# acc_trans currency

`acc_trans.curr` will be filled with (ar/ap/gl).curr.

