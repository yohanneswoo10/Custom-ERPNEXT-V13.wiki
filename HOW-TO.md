# THIS CODE IS FOR PRICING RULES TO WORK WITH PAYMENT TERMS IN ERPNEXT

## ADDED CODE IN 
### frappe-bench/apps/erpnext/erpnext/selling/sales_common.js

`campaign: function() {`
		`this.apply_pricing_rule();`
`},`

`/* ADDED THIS LINE TO ADD PRICING RULE BASE ON PAYMENT TERMS CONDITION */`
`payment_terms_template: function() {`
		`this.apply_pricing_rule();`
`},`
`/********************************************************************/`


### frappe-bench/apps/erpnext/erpnext/accounts/doctype/pricing_rule/pricing_rule.js

`set_options_for_applicable_for: function(frm) {`
	`var options = [""];`
	`var applicable_for = frm.doc.applicable_for;`
	`/* ADDED PAYMENT TERMS TEMPLATE IN OPTION TO BE WORK WITH PAYMENT TERMS */`
	`if(frm.doc.selling) {`
		`options = $.merge(options, ["Customer", "Customer Group", "Territory", "Sales Partner", "Campaign", "Payment Terms Template"]);`
	`}`
	`if(frm.doc.buying) {`
		`$.merge(options, ["Supplier", "Supplier Group"]);`
	`}`

	`set_field_options("applicable_for", options.join("\n"));`

	`if(!in_list(options, applicable_for)) applicable_for = null;`
	`frm.set_value("applicable_for", applicable_for);`
`}`

## EDIT Pricing Rule DOCTYPE IN ERPNEXT
![image](https://github.com/yohanneswoo10/Custom-ERPNEXT-V13/assets/20785004/c64441bf-f5be-4f32-b5ea-95d27ddd005f)
Under line 25 Applicable For click Edit
![image](https://github.com/yohanneswoo10/Custom-ERPNEXT-V13/assets/20785004/2e07dbbe-e2cc-4206-99e4-c6c28bbfaac4)
Add Payment Terms Template in Options
![image](https://github.com/yohanneswoo10/Custom-ERPNEXT-V13/assets/20785004/b01e7689-63b1-4add-b1ec-bf684e1cfbb0)
Add new row in Line 27 and set
* Label = Payment Terms Template
* Type = Link
* Name = payment_terms_template
* Options = Payment Terms Template
* Permissions = eval:doc.applicable_for=="Payment Terms Template"
![image](https://github.com/yohanneswoo10/Custom-ERPNEXT-V13/assets/20785004/d04886ee-e4a0-4b9e-acd2-c74cb935df31)
