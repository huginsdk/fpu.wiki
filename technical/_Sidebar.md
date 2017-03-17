## 1. Introduction
## 2. Library Implementation
## 3. Function Descriptions
### 3.1 Programming

[SetLogo](#311-string-setlogo-int-index-string-line)	
[GetLogo](#312-string-getlogo-int-index)	
[SetVATRate](#313-string-setvatrate-int-index-decimal-vatrate)	
[GetVATRate](#314-string-getvatrate-int-index-decimal-vatrate)	
[SetDepartment](#315-string-setdepartment-int-id-string-name-int-vatid-decimal-price-int-weighable)
[SetDepartment(with limit)](#316-string-setdepartment-int-id-string-name-int-vatid-decimal-price-int-weighable-decimal-limit)	
[GetDepartment](#317-string-getdepartment-int--deptid)	
[SetCreditInfo](#318-string-setcreditinfo-int-id-string-name)	
[GetCreditInfo](#319-string-getcreditinfoint-id)	
[SetCurrencyInfo](#3110-string-setcurrencyinfo-int-id-string-name-decimal-exchangerate)	
[GetCurrencyInfo](#3111-string-getcurrencyinfoint-id)	
[SetMainCategory](#3112-string-setmaincategory-int-id-string-name)	
[GetMainCategory](#3113-string-getmaincategory-int--maincatid)	
[SetSubCategory](#3114-string-setsubcategory-int-id-string-name-int-maincatid)	
[GetSubCategory](#3115-string-getsubcategory-int--subcatid)		
[SaveCashier](#3116-string-savecashier-int-cashierid-string-cashiername-string-cashierpass)		
[GetCashier](#3117-string-getcashier-int--cashierid)	
[SaveProduct](#3118-string-saveproduct-int-pluno-string-productname-int-deptid-decimal-price-int-weighable-string-barcode-int-subcatid)		
[GetProduct](#3119-string-getproductint-pluno)	
[LoadGraphicLogo](#3120-string-loadgraphiclogo-systemdrawingimage-imageobject)	
[SaveProgramOptions](#3121-string-saveprogramoptions-int--progname-string--progvalue)	
[GetProgramOptions](#3122-string-getprogramoptions-int--progname)
[GetEndOfReceiptNote](#3123-string-getendofreceiptnote-int--index)
[SetEndOfReceiptNote](#3124-string-setendofreceiptnote-int--index-string--line)	

### 3.2 Sale  

[PrintDocumentHeader](#321-string-printdocumentheader)	
[PrintDocumentHeader](#322-string-printdocumentheader-string-tckn_vkn-decimal-amount-int-doctype)
[PrintDocumentHeader](#323-string-printdocumentheader-int-doctype-string-tckn_vkn-string-docserial-datetime-docdatetime)
[PrintAdvanceDocumentHeader](#324-string-printadvancedocumentheader-string-tckn-string-name-decimal-amount)
[PrintCollectionDocumentHeader](#325-string-printcollectiondocumentheader-string-invoiceserial-datetime-invoicedate-decimal-amount-string-subscriberno-string-institutionname-decimal-comissionamount)
[PrintFoodDocumentHeader](#326-string-printfooddocumentheader-)
[PrintParkDocument](#327-string-printparkdocument-string-plate-datetime-entrencedate)	
[PrintItem](#328-string-printitem-int-pluno-decimal-quantity-decimal-amount-string-name-int-deptid-int-weighable)<br>
[PrintDepartment](#329-string-printdepartmentint-deptid-decimal-quantity-decimal-amount-string-name-int-weighable)	
[PrintAdjustment](#3210-string-printadjustment-int-adjustmenttype-decimal-amount-int-percentage)		
[Correction](#3211-string-correction-)	
[Void](#3212-string-voidint-pluno-decimal-quantity)<br>
[VoidDepartment](#3213-string-voiddepartmentint-deptid-string-deptname-decimal-quantity)	
[PrintSubtotal](#3214-string-printsubtotalbool-hardcopy)	
[PrintPayment](#3215-string-printpaymentint-paymenttype-int-index-decimal-paidtotal)	
[GetEFTCardInfo](#3216-string-geteftcardinfodecimal-amount)	
[GetEFTAuthorisation](#3217-string-geteftauthorisationdecimal-amount-int-installment-string-cardnumber)<br>
[SaveCardInfoList](#3218-string-savecardinfoliststring--cardlist)<br>
[VoidEFTPayment](#3219-string-voideftpaymentint-acquierid-int-batchno-int-stanno)<br>
[RefundEFTPayment](#3220-string-refundeftpaymentint-acquierid)<br>
[GetEFTSlipCopy](#3221-string-geteftslipcopyint-acquierid-int-batchno-int-stanno-int-zno-int-receiptno)<br>
[GetBankListOnEFT](#3222-getbanklistoneft-)<br>
[GetSalesInfo](#3223-string-getsalesinfo-)		
[VoidPayment](#3224-string-voidpaymentint-paymentsequenceno)	
[CloseReceipt](#3225-string-closereceiptbool-slipcopy)		
[VoidReceipt](#3226-string-voidreceipt-)	
[PrintReceiptBarcode](#3227-string-printreceiptbarcodestring-barcode)	
[PrintRemarkLine](#3228-string-printremarklinestring--lines)	
[PrintJSONDocument](#3229-string-printjsondocumentstring-jsonstr)
[PrintJSONDocumentDeptOnly](#3230-string-printjsondocumentdeptonlystring-jsonstr)
[PrintSalesDocument](#3231-string-printsalesdocumentstring-jsonstr)

### 3.3Reports  


[PrintXReport](#331-string-printxreportint-copy)	
[PrintXPluReport](#332-string-printxplureport-int--firstplu-int--lastplu-int--copy)		
[PrintSystemInfoReport](#333-printsysteminforeportint-copy)	
[PrintReceiptTotalReport](#334-printreceipttotalreportint-copy)	
[PrintZReport](#335-string-printzreport-)	
[PrintPeriodicDateReport](#336-string-printperiodicdatereport-datetime--firstday-datetime--lastday-int--copy-bool--detail)	
[PrintPeriodicZZReport](#337-string-printperiodiczzreport-int--firstz-int--lastz-int--hardcopy-bool--detail)	
[PrintEJPeriodicDay](#338-string-printejperiodic-datetime--day-int--copy)	
[PrintEJPeriodicDates](#339-string-printejperiodic-datetime--starttime-datetime--endtime-int--copy)	
[PrintEJPeriodicIndexes](#3310-string-printejperiodic-int--zstartid-int--docstartid-int--zendid-int--docendid-int--copy)
[PrintEndDayReport](#3311-string-printenddayreport-)	


### 3.4 Utility

[CheckPrinterStatus](#341-string-checkprinterstatus-)	
[SignInCashier](#342-string-signincashier-int--id-string--password)		
[CheckCashierIsValid](#343-string-checkcashierisvalid-int--id-string--password)		
[CashIn](#344-string-cashin-decimal--amount)	
[CashOut](#345-string-cashout-decimal--amount)	
[Connect](#346-bool-connect-object-connobj-hugincommondeviceinfo-serverinfo)	
[GetDrawerInfo](#347-string-getdrawerinfo-)		
[GetLastDocumentInfo](#348-string-getlastdocumentinfo-bool--lastz)	
[ClearError](#349-string-clearerror-)	
[OpenDrawer](#3410-string-opendrawer-)	
[StartNFReceipt](#3411-string-startnfreceipt-)	
[WriteNFLine](#3412-string-writenfline-string--lines)	
[CloseNFReceipt](#3413-string-closenfreceipt-)	









