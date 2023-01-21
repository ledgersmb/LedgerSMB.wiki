```mermaid
flowchart TD
start[Get check prefix from config] 
checkScn{{'scn' not null and not empty?}}
checkScnNumeric{{'scn' numeric only?}}
prepScn[Add check prefix to 'scn']
checkScnTxn{{Any uncleared txn-s with scn and post date? 'match 1'}}
scnNoMatch[Create a recon line using amount/balance/date]
scnExactMatch{{Update matching item with entry balance & date}}
scnMultiMatch{{Same, with same balance amount? 'match 2' }}
scnMMNoBalance{{Match smallest balance item from 'match 1' }}
scnMMMultiBalance{{Match first item from 'match 2'}}
scnMMUpdate[Update matched item with entry data]



start --> checkScn
checkScn -->|yes| checkScnNumeric
checkScn -->|no| checkScnTxn
checkScnNumeric -->|yes| prepScn
prepScn --> checkScnTxn
checkScnNumeric -->|no| checkScnTxn
checkScnTxn -->|count=0| scnNoMatch
checkScnTxn -->|count=1| scnExactMatch
checkScnTxn -->|count>1| scnMultiMatch
scnMultiMatch -->|count=0| scnMMNoBalance
scnMMNoBalance --> scnMMUpdate
scnMultiMatch -->|count=1| scnMMUpdate
scnMultiMatch -->|count>1| scnMMMultiBalance
scnMMMultiBalance --> scnMMUpdate

```