
> Work in progress, please feel free to join the effort 

## Goals

The intent is to have full eProcurement based on PEPPOL Business Interoperability Specifications (BIS) and derivates for LedgerSMB, eventually. 
 
* e-Invoices
* e-Despatch Advices
* e-Orders
* e-Catalogues



validation portal
test data sets

How to fit it into the application in all its aspects.
(Ui, code integration, other aspects)

I start working on that..  I have a validation project from the Norwegian implementation.
## Kick off 
Started as a question 12. mars 2017 on https://vector.im/develop/#/room/#ledgersmb:matrix.org (slightly edited).
* hasorli; ehuelsmann: Do you have experience with http://www.peppol.eu/  and eInvoicing ?
* Yves; hasorli: Looks to me like OpenBusiness we were discussing last summer.
* ehuelsmann; hasorli: we just [implemented](https://github.com/ledgersmb/LedgerSMB/search?utf8=%E2%9C%93&q=iso20022) [iso20022](https://en.wikipedia.org/wiki/ISO_20022); I think it makes sense to move to these standards as they are adopted by the EU.
* hasorli; ehuelsmann: "governments all over EU are starting to require it "  It`s already a requirement in Norway. The result of that is that the private sector are up an running, and push other private companies to implement it.
* ehuelsmann: I suggest try to find common ground between Chris's efforts and the efforts required to get the standard implemented from the client perspective (the component which connects to the gateway)

 
