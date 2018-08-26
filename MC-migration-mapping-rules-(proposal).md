Mapping of 'amount' field from pre-MC to post-MC `acc_trans` table


|  fx trans | fx ind | fx gain/loss acc | target   | description |
|-----------|--------|------------------|----------|-------------|
|     n     |   n/a  |   n/a            | fc + bc  |             |
|     y     |    y   |    n             | fc       |             |
|     y     |    n   |    n             | bc       |             |
|     y     |    n   |    y             | bc       | fx gain/loss adjustments post with an `f` fx_transaction instead of `t` ; this line compensates that  |
|     y     |    n   |    y             | ERROR    |             |


 