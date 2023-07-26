These variables were extracted 2020-06-30 from the then-master-branch.
Added shipping variables based on work on 2023-07-26.


# Product receipt (instead of purchase invoice??)

 * (company setup data)
   * businessnumber
   * company
   * tel
   * fax
   * address
 * (vendor data)
   * vendornumber
   * name
   * line_one
   * line_two
   * city
   * state
   * zipcode
   * country
   * contact
   * vendorphone
   * vendorfax
   * vendortaxid
   * sic
   * iban
   * bic
   * remark
   * startdate
   * enddate
 * (billing data)
   * name
   * address1
   * address2
   * city
   * state
   * zipcode
   * country
   * contact
   * phone
   * email
 * (shipping data)
   * shipto (true/false; indicates billing=shipping (false) or separate ones (true))
   * shiptoname
   * shiptoaddress1
   * shiptoaddress2
   * shiptocity
   * shiptostate
   * shiptozipcode
   * shiptocountry
   * shiptocontact
   * shiptophone
   * shiptoemail
 * (arrays; elements belong to consecutive lines)
   * number [=partnumber]
   * item_description
   * qty
   * unit
   * sellprice
   * discount
   * linetotal
 * invtotal (sum of linetotal-s)


# Order (Sales+Purchase) / Quotation / Request for Quote

 * (company setup data)
   * businessnumber
   * company
   * tel
   * fax
   * address
 * ordnumber
 * transdate
 * reqdate
 * terms
 * taxincluded
 * shippingpoint
 * shipvia
 * notes
 * intnotes
 * curr
 * employee
 * employee_id
 * legal_name
 * closed
 * quonumber
 * language_code
 * ponumber
 * (billing data)
   * name
   * address1
   * address2
   * city
   * state
   * zipcode
   * country
   * contact
   * phone
   * email
 * (shipping data)
   * shipto (true/false; indicates billing=shipping (false) or separate ones (true))
   * shiptoname
   * shiptoaddress1
   * shiptoaddress2
   * shiptocity
   * shiptostate
   * shiptozipcode
   * shiptocountry
   * shiptocontact
   * shiptophone
   * shiptoemail
 * (arrays; elements belong to consecutive lines)
   * part
   * service
   * description
   * taxrates
   * runningnumber
   * number
   * sku
   * qty
   * ship
   * unit
   * bin
   * serialnumber
   * requiredate
   * projectnumber
   * sellprice
   * listprice
   * netprice
   * discount
   * discountrate
   * linetotal
   * weight
   * itemnotes
   * lineitems
     * amount
     * tax
 * ordtotal (sum of linetotal-s)
 * totalqty
 * totalship
 * totalweight
 * totalshipweight
 * taxrates
 * (per tax account)
   * taxbaseinclusive
   * taxbase
   * tax
   * taxsummary
   * taxdescription
   * taxrate
   * taxnumber
 * subtotal
 * text_decimal
 * text_amount
 * integer_amount


# Sales invoice

 * (company setup data)
   * businessnumber
   * company
   * tel
   * fax
   * address
 * invnumber
 * ordnumber
 * quonumber
 * exchangerate
 * shippingpoint
 * shipvia
 * terms
 * notes
 * intnotes
 * duedate
 * taxincluded
 * curr
 * employee_id
 * employee
 * till **deprecated**
 * reverse
 * customer_id
 * language_code
 * ponumber
 * crdate
 * on_hold
 * description
 * setting_sequence
 * (customer details)
   * customernumber
   * name
   * address1
   * address2
   * city
   * state
   * zipcode
   * country
   * sic
   * iban
   * remark
   * startdate
   * enddate
 * (shipping data)
   * shipto (true/false; indicates billing=shipping (false) or separate ones (true))
   * shiptoname
   * shiptoaddress1
   * shiptoaddress2
   * shiptocity
   * shiptostate
   * shiptozipcode
   * shiptocountry
   * shiptocontact
   * shiptophone
   * shiptoemail
 * duedate
 * transdate [aka `invdate`]
 * terms
 * weightunit
 * (per line)
   * part
   * service
   * description
   * runningnumber
   * number
   * image
   * sku
   * serialnumber
   * bin
   * qty
   * ship
   * unit
   * deliverydate
   * projectnumber
   * sellprice
   * listprice
   * netprice
   * discount
   * discountrate
   * linetotal
   * weight
   * itemnotes
   * taxrates
   * lineitems
     * amount
     * tax
   * linetax
 * totalqty
 * totalship
 * totalweight
 * totalweightship
 * totalparts
 * totalservices
 * (per tax account)
   * taxbaseinclusive
   * taxbase
   * tax
   * taxdescription
   * taxrate
   * taxnumber
 * (per payment)
   * payment (what does it contain??)
   * paymentaccount
   * paymentdate
   * paymentsource
   * paymentmemo
 * paid
 * subtotal
 * invtotal
 * decimal
 * text_decimal
 * text_amount
 * integer_amount
 * total


# Payment (bulk)

 * company
 * address
 * (batch data)
   * batch_description
   * batch_control_code
 * checks (array)
   * amount
   * invoices (array)
     * paid
     * invnumber
     * invoice_date
     * due
     * payment
     * invoice
     * net
   * source
   * entity_class
   * text_amount
   * decimal
   * amount
   * name
   * meta_number
   * control_code
   * cash_account_id
   * tax_id
   * street1
   * street2
   * street3
   * city
   * state
   * mail_code
   * country


# Payment (single)

 * header_info (array)
   * payment_id (technical)
   * payment_reference
   * payment_date
   * legal_name
   * amount
   * employee_first_name
   * employee_last_name
   * currency
   * notes
 * line_info (array)
   * payment_id (technical)
   * entry_id (technical)
   * link_type (technical)
   * trans_id (technical)
   * invoice_number
   * chart_id (technical)
   * chart_accno
   * chart_description
   * amount
   * trans_date
   * source
   * cleared
   * memo
   * invoice_id (technical)
   * approved
   * cleared_on
   * reconciled_on

