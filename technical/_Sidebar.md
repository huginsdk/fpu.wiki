##1. Introduction
##2. Library Implementation
##3. Function Descriptions
###3.1 Programming

[SetDepartment](#311-string-setdepartment-int-id-string-name-int-vatid-decimal-price-int-weighable)  
[GetDepartment](#312-string-getdepartment-int--deptid)  
[SetCreditInfo](#313-string-setcreditinfo-int-id-string-name)  
[GetCreditInfo](#314-string-getcreditinfoint-id)  
[SetCurrencyInfo](#315-string-setcurrencyinfo-int-id-string-name-decimal-exchangerate)  
[GetCurrencyInfo](#316-string-getcurrencyinfoint-id)  
[SetMainCategory](#317-string-setmaincategory-int-id-string-name)  
[GetMainCategory](#318-string-getmaincategory-int--maincatid)  
[SetSubCategory](#319-string-setsubcategory-int-id-string-name-int-maincatid)  
[GetSubCategory](#3110-string-getsubcategory-int--subcatid)  
[SaveCashier](#3111-string-savecashier-int-cashierid-string-cashiername-string-cashierpass)  
[GetCashier](#3112-string-getcashier-int--cashierid)  
[SignInCashier](#3113-string-signincashier-int--id-string--password)  
[CheckCashier](#3114-string-checkcashierisvalid-int--id-string--password)  
[GetLogo](#3115-string-getlogo-int-index)  
[GetDateTime](#3116-systemdatetime-getdatetime-)  
[GetVATRate](#3117-string-getvatrate-int-index)  
[SaveProduct](#3118-string-saveproduct-int-pluno-string-productname-int-deptid-decimal-price-int-weighable-string-barcode-int-subcatid)  
[GetProduct](#3119string-getproductint-pluno)  
[SaveGMPConnectionInfo](#3120string-savegmpconnectioninfo-string--ip-int--port)  
[LoadGraphicLogo](#3121string-loadgraphiclogo-systemdrawingimage-imageobject)   
[GetProgramOptions](#3122string-getprogramoptions-int--progname)  
[SaveProgramOptions](#3123string-saveprogramoptions-int--progname-string--progvalue)  

###3.2 Sale  

[PrintReceiptHeader](#321-string-printreceiptheader)  
[PrintDocumentHeader](#322-string-printdocumentheader-int--doctype-string--docserial-decimal--amount-systemdatetime-date)  
[PrintItem](#323-string-printitem-int-pluno-decimal-quantity-decimal-amount-string-name-int-deptid)  
[PrintAdjustment](#324-string-printadjustment-int-adjustmenttype-decimal-amount-int-percentage)  
[Correction](#325-string-correction-)  
[VoidItem](#326-string-voiditemint-pluno-decimal-quantity)  
[PrintSubtotal](#327-string-printsubtotal-)  
[PrintPayment](#328-string-printpayment-int-paymenttype-int-index-decimal-paidtotal)  
[CloseReceipt](#329-string-closereceipt-)  
[VoidReceipt](#3210-string-voidreceipt-)  
[PrintReceiptBarcode](#3211-string-printreceiptbarcodestring-barcode)  
[PrintRemarkLine](#3212-string-printremarkline-string--line)  

###3.3Reports  

[PrintXReport](#331-string-printxreportint-copy)  
[PrintXPluReport](#332-string-printxplureport-int--firstplu-int--lastplu-int--copy)  
[PrintZReport](#333-string-printzreport-int-copy)  
[PrintPeriodicDateReport](#334-string-printperiodicdatereport-datetime--firstday-datetime--lastday-int--copy-bool--detail)  
[PrintPeriodicZZReport](#335-string-printperiodiczzreport-int--firstz-int--lastz-int--hardcopy-bool--detail)  
[PrintEJPeriodicDay](#336-string-printejperiodic-datetime--day-int--copy)  
[PrintEJPeriodicDates](#337-string-printejperiodic-datetime--starttime-datetime--endtime-int--copy)  
[PrintEJPeriodicIndexes](#338-string-printejperiodic-int--zstartid-int--docstartid-int--zendid-int--docendid-int--copy)  

###3.4 Utility

[CheckPrinterStatus](#341-string-checkprinterstatus-)  
[CashIn](#342-string-cashin-decimal--amount)  
[CashOut](#343-string-cashout-decimal--amount)  
[Connect](#344-bool-connect-object-connobj-hugincommondeviceinfo-serverinfo)   
[GetDrawerInfo](#345-string-getdrawerinfo-)  
[GetLastDocumentInfo](#346-string-getlastdocumentinfo-bool--lastz)  
[InterruptReport](#347-string-interruptreport-)  
[OpenDrawer](#348-string-opendrawer-)  
[StartNFReceipt](#349-string-startnfreceipt-)  
[WriteNFLine](#3410-string-writenfline-string--lines)  
[CloseNFReceipt](#3411-string-closenfreceipt-)  