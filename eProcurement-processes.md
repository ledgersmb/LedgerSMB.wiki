
> Work in progress, please feel free to join the effort 

## Goals

The intent is to have [full eProcurement](http://www.peppol.eu/peppol_elements/-transport-infrastructure) based on [PEPPOL Business Interoperability Specifications (BIS) (v2-mandatory)](http://www.peppol.eu/ressource-library/technical-specifications/post-award/mandatory) and derivates for LedgerSMB, eventually. 
 
* [e-Invoices](http://www.peppol.eu/peppol_elements/einvoicing)
* e-Dispatch Advices
* [e-Orders](http://www.peppol.eu/peppol_elements/eordering)
* [e-Catalogues](http://www.peppol.eu/peppol_elements/ecatalogue)

Communicate with a "Digital Capability Publisher" and "Access-Point"


## Subsets and customizations
[Universal_Business_Language#Subsets_and_customizations_of_UBL](https://en.wikipedia.org/wiki/Universal_Business_Language#Subsets_and_customizations_of_UBL)

### Norway
CEN BII as a base for the EHF formats and the Universal Business Language (UBL) as a foundation for the implemented syntax. 
* [e-Invoices creditnote](https://vefa.difi.no/ehf/guide/invoice-and-creditnote/2.0/en/)  :  [Implementing invoice](https://vefa.difi.no/ehf/getting-started/implementing-invoice/)
* [vefa-validator](https://github.com/difi/vefa-validator) : https://vefa.difi.no/validator/
* [Usage statistics](https://www.anskaffelser.no/digitalisering/statistikk/elma-antall-mottakere)  Jan 2017: 4,04 mill invoices and about 70 000 receivers. Aprox 1000 receivers are added each month. 
* [EHF Invoice 2.0 Stylesheet](https://github.com/difi/vefa-ehf-stylesheet/tree/master/EHFInvoice/2.0) may be used to render invoices and creditnotes implementing EHF Invoice and Creditnote 2.0.x.

### Dutch 
UBL-OHNL customization via Digipoort or the Simplerinvoicing customization via PEPPOL

### Canada
UBL 2.1 as Canadian national standard CAN/CSA-ISO/IEC 19845:16

### Australia
* [Digital Business Council](http://digitalbusinesscouncil.com.au/)  "initial focus is on electronic invoicing"
* http://ubl.xml.org/news/australia-choses-ubl-for-whole-of-economy-einvoicing

validation portal
test data sets

## How to fit it into the application in all its aspects.
(Ui, code integration, other aspects)

Design a UBL XML Library: output/input from pipes and files

Note: Akretion have implemented UBL in Odoo (Pyton). Url`s in [Resources](#Resources)
## Selection of Libray
Chris [implementation](https://github.com/ledgersmb/LedgerSMB/search?utf8=%E2%9C%93&q=iso20022) of [iso20022](https://en.wikipedia.org/wiki/ISO_20022) xml (bank statements) use XML::Simple, but the [cpan documentation](http://search.cpan.org/~grantm/XML-Simple-2.22/lib/XML/Simple.pm) states:  "You really don't want to use this module in new code. "  It is probably not a good idea to continue with XML::Simple. [ehuelsmann agree](https://riot.im/app/#/room/!qyoLumPqusaXqFJNyK:matrix.org/$1489658058536718LDiwk:matrix.org)

ehuelsmann
10:54Hmm. If it says that, then no.
My preference would be to use xml::libxml or xml::twig. We depend on either, so feel free to use either.

### How to handle country subsets and customizations?
(Ui, code integration, other aspects)

## "Approvals"
![UBL Ready logo](http://ublready.com/wp-content/uploads/2017/03/ublready_shadow_316x99.jpg)

UBL Ready is a not for profit initiative to promote UBL e-invoicing by ‘approved’ accounting software. "Achieving the  ‘UBL Ready’ label is free and as simple by filling out the application form."  
http://ublready.com/get-started-guide/

UBL Ready have test data. 


## Resources
* http://ubl.xml.org/   OASIS UBL (ISO/IEC 19845) International Standard.
* [UBL spreadsheet ](https://docs.google.com/document/d/1RSvewwdS-lp4sl-gYHI5gjNxrgXXqCc5wuA6UI5hhWA/view) Version 2.0 - 2.2
* http://www.cenbii.eu/  CEN Workshop on Business Interoperability Interfaces for public procurement in Europe
* http://ublready.com/get-started-guide   UBL Ready in 5 steps
* https://en.wikipedia.org/wiki/Schematron

### Toolbox                                                                                |  
  > Not tested - if you use the tools, please add comments.   
* [Oxalis](https://github.com/difi/oxalis) - PEPPOL Access Point open source implementation 
* [xa-lichen](https://github.com/Xalgorithms/xa-lichen) A web application that accepts and

### Implementations 
* UBL-based electronic orders in Odoo  
  http://www.akretion.com/blog/akretion-adds-support-for-ubl-based-electronic-orders-in-odoo
* import of e-fff invoices in Odoo
  http://www.akretion.com/blog/akretion-adds-support-for-the-import-of-e-fff-invoices-in-odoo
* Kode: https://github.com/OCA/account-invoicing/pull/122
* Akretion code changes to Odoo :  https://youtu.be/bs8GPYlHa9Y?t=1091


### United Nations Economic Commission for Europe (UNECE)

Cross Industry Invoice (CII)  http://tfig.unece.org/contents/cross-industry-invoice-cii.htm

>"XML, such as UN/CEFACT CCTS, which separates the semantic layer from the syntactic. Many of these newer messages actively developed by Standards Organizations, such as UBL, UN/CEFACT CCL and WCO Data Model, are based on this CCTS."
http://tfig.unece.org/contents/technical-specifications.htm


## Kick off 
Started as a question 12. mars 2017 on https://vector.im/develop/#/room/#ledgersmb:matrix.org (slightly edited).
* hasorli; ehuelsmann: Do you have experience with http://www.peppol.eu/  and eInvoicing ?
* Yves; hasorli: Looks to me like OpenBusiness we were discussing last summer.
* ehuelsmann; hasorli: we just [implemented](https://github.com/ledgersmb/LedgerSMB/search?utf8=%E2%9C%93&q=iso20022) [iso20022](https://en.wikipedia.org/wiki/ISO_20022); I think it makes sense to move to these standards as they are adopted by the EU.
* hasorli; ehuelsmann: "governments all over EU are starting to require it "  It`s already a requirement in Norway. The result of that is that the private sector are up an running, and push other private companies to implement it.
* ehuelsmann: I suggest try to find common ground between Chris's efforts and the efforts required to get the standard implemented from the client perspective (the component which connects to the gateway)

 
