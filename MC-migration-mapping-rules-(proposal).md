Mapping of 'amount' field from pre-MC to post-MC `acc_trans` table


|  fx trans | fx ind | fx gain/loss acc | target   | description |
|-----------|--------|------------------|----------|-------------|
|     n     |   n/a  |   n/a            | fc + bc  |             |
|     y     |    t   |    n             | fc       |             |
|     y     |    f   |    n             | bc       |             |
|     y     |    f   |    y             | bc       | fx gain/loss adjustments post with an `f` fx_transaction instead of `t` ; this line compensates that  |
|     y     |    f   |    y             | ERROR    |             |

Columns:
* fx trans: transaction currency (curr field of ar, ap or gl tables) != default currency
* fx ind: acc_trans.fx_transaction field value
* fx gain/loss acc: 