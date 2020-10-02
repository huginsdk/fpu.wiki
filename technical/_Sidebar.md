## 1. Introduction
## 2. Library Implementation
## 3. Function Descriptions
### 3.1 Programming

[SetLogo](#311-string-setlogo-int-index-string-line)<br>
[GetLogo](#312-string-getlogo-int-index)<br>	
[SetVATRate](#313-string-setvatrate-int-index-decimal-vatrate)<br>
[GetVATRate](#314-string-getvatrate-int-index-decimal-vatrate)<br>	
[SetDepartment](#315-string-setdepartment-int-id-string-name-int-vatid-decimal-price-int-weighable)<br>
[SetDepartment(with limit)](#316-string-setdepartment-int-id-string-name-int-vatid-decimal-price-int-weighable-decimal-limit)<br>	
[GetDepartment](#317-string-getdepartment-int--deptid)<br>	
[SetCreditInfo](#318-string-setcreditinfo-int-id-string-name)<br>	
[GetCreditInfo](#319-string-getcreditinfoint-id)<br>	
[SetCurrencyInfo](#3110-string-setcurrencyinfo-int-id-string-name-decimal-exchangerate)<br>	
[GetCurrencyInfo](#3111-string-getcurrencyinfoint-id)<br>	
[SetMainCategory](#3112-string-setmaincategory-int-id-string-name)<br>	
[GetMainCategory](#3113-string-getmaincategory-int--maincatid)<br>	
[SetSubCategory](#3114-string-setsubcategory-int-id-string-name-int-maincatid)<br>	
[GetSubCategory](#3115-string-getsubcategory-int--subcatid)<br>		
[SaveCashier](#3116-string-savecashier-int-cashierid-string-cashiername-string-cashierpass)<br>		
[GetCashier](#3117-string-getcashier-int--cashierid)<br>	
[SaveProduct](#3118-string-saveproduct-int-pluno-string-productname-int-deptid-decimal-price-int-weighable-string-barcode-int-subcatid)<br>		
[GetProduct](#3119-string-getproduct-int-pluno)<br>	
[LoadGraphicLogo](#3120-string-loadgraphiclogo-systemdrawingimage-imageobject)<br>	
[SaveProgramOptions](#3121-string-saveprogramoptions-int--progname-string--progvalue)<br>	
[GetProgramOptions](#3122-string-getprogramoptions-int--progname)<br>
[GetEndOfReceiptNote](#3123-string-getendofreceiptnote-int--index)<br>
[SetEndOfReceiptNote](#3124-string-setendofreceiptnote-int--index-string-line)<br>

### 3.2 Sale  

[PrintDocumentHeader](#321-string-printdocumentheader-)<br>	
[PrintDocumentHeader](#322-string-printdocumentheader-string-tckn_vkn-decimal-amount-int-doctype)<br>
[PrintDocumentHeader](#323-string-printdocumentheader-int-doctype-string-tckn_vkn-string-docserial-datetime-docdatetime)<br>
[PrintAdvanceDocumentHeader](#324-string-printadvancedocumentheader-string-tckn-string-name-decimal-amount)<br>
[PrintCollectionDocumentHeader](#325-string-printcollectiondocumentheader-string-invoiceserial-datetime-invoicedate-decimal-amount-string-subscriberno-string-institutionname-decimal-comissionamount)<br>
[PrintFoodDocumentHeader](#326-string-printfooddocumentheader-)<br>
[PrintParkDocument](#327-string-printparkdocument-string-plate-datetime-entrencedate)<br>
[PrintItem](#328-string-printitem-int-pluno-decimal-quantity-decimal-amount-string-name-int-deptid-int-weighable)<br>
[PrintDepartment](#329-string-printdepartment-int-deptid-decimal-quantity-decimal-amount-string-name-int-weighable)<br>	
[PrintAdjustment](#3210-string-printadjustment-int-adjustmenttype-decimal-amount-int-percentage)<br>		
[Correct](#3211-string-correct-)<br>
[Void](#3212-string-void-int-pluno-decimal-quantity)<br>
[VoidDepartment](#3213-string-voiddepartment-int-deptid-string-deptname-decimal-quantity)<br>	
[PrintSubtotal](#3214-string-printsubtotal-bool-hardcopy)<br>	
[PrintPayment](#3215-string-printpayment-int-paymenttype-int-index-decimal-paidtotal)<br>	
[GetEFTCardInfo](#3216-string-geteftcardinfo-decimal-amount)<br>	
[GetEFTAuthorisation](#3217-string-geteftauthorisation-decimal-amount-int-installment-string-cardnumber)<br>
[SaveCardInfoList](#3218-string-savecardinfolist-string-cardlist)<br>
[VoidEFTPayment](#3219-string-voideftpayment-int-acquierid-int-batchno-int-stanno)<br>
[RefundEFTPayment](#3220-string-refundeftpayment-int-acquierid-decimal-amount)<br>
[GetEFTSlipCopy](#3221-string--geteftslipcopy-int-acquierid-int-batchno-int-stanno-int-zno-int-receiptno)<br>
[GetBankListOnEFT](#3222-string-getbanklistoneft-)<br>
[GetSalesInfo](#3223-string-getsalesinfo-)<br>		
[VoidPayment](#3224-string-voidpayment-int-paymentsequenceno)<br>	
[CloseReceipt](#3225-string-closereceipt-bool-slipcopy)	<br>	
[VoidReceipt](#3226-string-voidreceipt-)<br>	
[PrintReceiptBarcode](#3227-string-printreceiptbarcode-string-barcode)<br>
[PrintReceiptBarcode(with barcode type)](#3233-string-printreceiptbarcode-int-barcodetype-string-barcode)<br>	
[PrintRemarkLine](#3228-string-printremarkline-string--lines)<br>	
[PrintJSONDocument](#3229-string-printjsondocument-string-jsonstr)<br>
[PrintJSONDocumentDeptOnly](#3230-string-printjsondocumentdeptonly-string-jsonstr)<br>
[PrintSalesDocument](#3231-string-printsalesdocument-string-jsonstr)<br>
[PrintCurrentAccountCollectionDocumentHeader](#3232-string-printcurrentaccountcollectiondocumentheader-string-tcknvkn-string-customername-string-docserial-datetime-docdate-decimal-amount)<br>
[PrintReceiptBarcode](#3233-string-printreceiptbarcode-int-barcodetype-string-barcode)<br>
[PrintEDocumentCopy](#3234-string-printedocumentcopyint-doctype-string-lines)<br>
[PrintSlip](#3235-string-printslipint-type-string-lines)<br>
[PrintInvoiceHeader](#3236-string-printinvoiceheaderdatetime-invoicedt-string-serial-string-orderno-customer-customerinfo)<br>
[PrintReturnDocumentHeader](#3237-string-printreturndocumentheaderdatetime-invoicedt-string-serial-string-orderno-customer-customerinfo)<br>
[PrintSelfEmployementHeader](#3238-string-printselfemployementheadercustomer-customer-service-services)<br>
[PrintSubtotal](#3239-string-printsubtotaldecimal-stoppageamount)<br>
[RefundEFTPayment](#3240-string-refundeftpaymentint-acquierid)<br>

### 3.3Reports  


[PrintXReport](#331-string-printxreport-int-copy)<br>	
[PrintXPluReport](#332-string-printxplureport-int--firstplu-int--lastplu-int--copy)<br>		
[PrintSystemInfoReport](#333-printsysteminforeport-int-copy)<br>	
[PrintReceiptTotalReport](#334-printreceipttotalreport-int-copy)<br>
[PrintZReport](#335-string-printzreport-)<br>	
[PrintPeriodicDateReport](#336-string-printperiodicdatereport-datetime--firstday-datetime--lastday-int--copy-bool--detail)<br>	
[PrintPeriodicZZReport](#337-string-printperiodiczzreport-int--firstz-int--lastz-int--hardcopy-bool--detail)<br>	
[PrintEJPeriodicDay](#338-string-printejperiodic-datetime--day-int--copy)<br>	
[PrintEJPeriodicDates](#339-string-printejperiodic-datetime--starttime-datetime--endtime-int--copy)<br>	
[PrintEJPeriodicIndexes](#3310-string-printejperiodic-int--zstartid-int--docstartid-int--zendid-int--docendid-int--copy)<br>
[PrintEJDetail](#3311-string-printejdetail-int-copy)<br>
[PrintEndDayReport](#3312-string-printenddayreport-)<br>	
[PrintZReport](#3313-string-printzreportint-copy)<br>
[PrintZReport](#3314-string-printzreportint-count-decimal-amount-bool-isaffectdrawer)<br>
[GetReportContent](#3315-string-getreportcontent)<br>
[PrintODocPeriodic](#3316-string-printodocperiodicdatetime-firstdate-datetime-lastdate-int-odoctype)<br>
[PrintODocPeriodic](#3317-string-printodocperiodicint-odoctype)<br>


### 3.4 Utility

[CheckPrinterStatus](#341-string-checkprinterstatus-)<br>	
[SignInCashier](#342-string-signincashier-int--id-string--password)<br>		
[CheckCashierIsValid](#343-string-checkcashierisvalid-int--id-string--password)<br>		
[CashIn](#344-string-cashin-decimal--amount)<br>	
[CashOut](#345-string-cashout-decimal--amount)<br>	
[Connect](#346-bool-connect-object-connobj-hugincommondeviceinfo-serverinfo)<br>	
[GetDrawerInfo](#347-string-getdrawerinfo-)<br>		
[GetLastDocumentInfo](#348-string-getlastdocumentinfo-bool--lastz)<br>	
[ClearError](#349-string-clearerror-)<br>	
[OpenDrawer](#3410-string-opendrawer-)<br>	
[StartNFReceipt](#3411-string-startnfreceipt-)<br>	
[WriteNFLine](#3412-string-writenfline-string--lines)<br>	
[CloseNFReceipt](#3413-string-closenfreceipt-)<br>
[GetLastLog](#3414-string-getlastlog-)<br>
[GetECRVersion](#3415-string-getecrversion-)<br>	
[GetDailySummary](#3416-string-getdailysummary-)<br>

### 3.5 Properties

[Printer](#351-icompactprinter-printer)<br>
[FiscalRegisterNo](#352-string-fiscalregisterno)<br>
[IsVx675](#353-bool-isvx675)<br>
[LogDirectory](#354-string-logdirectory)<br>
[LogerLevel](#355-int-logerlevel)<br>
[LibraryVersion](#356-string-libraryversion)<br>
[PrinterBufferSize](#357-int-printerbuffersize)<br>




