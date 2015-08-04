##1. [Introduction](#1introduction)
##2. Library Implementation
##3. Function Descriptions
###3.1 [Programming](#31programming)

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
[CheckCashier]  
[GetLogo]
[GetDateTime]  
[GetVATRate]  
[SaveProduct]  
[GetProduct] 
[SaveGMPConnectionInfo]  
[LoadGraphicLogo]   
[GetProgramOptions]  
[SaveProgramOptions]  

###3.2 Sale

[PrintReceiptHeader]  
[PrintDocumentHeader]  
[PrintItem]   
[PrintAdjustment]  
[Correction]  
[VoidItem]  
[PrintSubtotal]  
[PrintPayment]  
[CloseReceipt]  
[VoidReceipt]  
[PrintReceiptBarcode]  
[PrintRemarkLine]  

###3.3Reports

[PrintXReport]  
[PrintXPluReport]  
[PrintZReport]  
[PrintPeriodicDateReport]  
[PrintPeriodicZZReport]  
[PrintEJPeriodic]  
[PrintEJPeriodic]  
[PrintEJPeriodic]  

###3.4 Utility

[CheckPrinterStatus]  
[CashIn]  
[CashOut]  
[Connect]   
[GetDrawerInfo]  
[GetLastDocumentInfo]  
[InterruptReport]  
[OpenDrawer]  
[StartNFReceipt]  
[WriteNFLine]  
[CloseNFReceipt]  