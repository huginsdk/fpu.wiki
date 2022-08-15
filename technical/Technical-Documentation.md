## 1. Introduction

1. Introduction

This document has been prepared for ensure communication between Fiscal Printer and user side(PC) by CompactPrinter interface.

CompactPrinter is a cross platform dynamic link library. For C# version, minimum requirement is .NET Framework 4 on Windows 7.

## 2. Library Implementation

 Library functions are grouped in five sections:

- Programming Functions
- Sale Functions
- Report Functions
- Service Functions
- Utility Functions

These functions get specific parameters and return boolean or string values. Functions which return boolean value are operational functions like ger or set. There is a special structure for string functions. This structure is formed in-line and sequential strings are seperated by pipe character( '|' ).

    <String1>|<String2>|<String3>|................

First two strings are error code and status values. Other parameter strings vary depending on relevant function.

    <ErrorCode>|<StatusValue>|<Parameter1>|<Parameter2>|................

There are four DLLs in the package:

- Hugin.Common.dll
- Hugin.GMPCommon.dll
- Hugin.ExDevice.dll
- Hugin.POS.CompactPrinter.FPUdll

Hugin.Common.dll contains helper functions for other DLL's and project. Also it contains DeviceInfo class which is required for sending software vendor information (legal requirment) to Compact Printer as a parameter on matching state. Hugin.GMPCommon.dll and Hugin.ExDevice.dll libraries are used for low level operations. Hugin.POS.CompactPrinter.dll uses these DLLs. So you do not need to reference them. Our main function are located in Hugin.POS.CompactPrinter.dll.

You have to implement your connection(Serial Port or TCP/IP) and create a connection object to send Compact Printer initialization on your application side. After created your printer object from Compact Printer interface and set Fiscal ID (e.g FA12345678) to CompactPrinter.FiscalRegisterNo feature. And now you can call connect function for connection and matching operations. You can see more detailed source code parts on below.

```csharp
/// <summary>
/// Starts matching with ECR
/// </summary>
/// <param name="commObj">connection object(SerialPort or TCP/IP)</param>
/// <param name="serverInfo">device info object</param>
/// <returns>true if operations are done successfully</returns>
bool Connect(Object commObj, DeviceInfo serverInfo);
```

You can see more details about Connect() function in function definitions section.

```csharp
ICompactPrinter compactPrinter = new CompactPrinter();
// Set Fiscal No
compactPrinter.FiscalRegisterNo = "FA12345678";
// Send connection object and device info
compactPrinter.Connect(conn.ToObject(), serverInfo);
```

After succesfully establishing the connection, you can use all the public functions. Some example operation flows are shown below:

Sale item:

- Connect to printer
- Sign in cashier
- Start receipt
- Sell item(s)
- Pay amount 
- Close receipt

Send PLU data:

- Connect to printer
- Sign in cashier(program authorized)
- Save product with suitable function with needed arguments.

Change Logo Lines:

 - Connect to printer
 - Sign in with cashier 9
 - Print Z Report
 - Get current logo lines by given index number
 - Change necessary item
 - Set logo lines on correct index
 - Exit service mode

## 2.1.Example - Selling an item

Creating TCP/IP or Serial Port connection to FPU on client side:

```csharp
if (tabConn.SelectedTab == tabComPort)
{
this.Connection = new SerialConnection(cmbPorts.Text, int.Parse(txtBaudrate.Text));
}
else
{
int port = Convert.ToInt32(txtTcpPort.Text);
this.Connection = new TCPConnection(txtTCPIP.Text, port);
}

this.Connection.Open();


```

Serial Port Open():

```csharp
public void Open()
{
sp = new SerialPort(portName, baudRate);
sp.WriteTimeout = 4600;
sp.ReadTimeout = 4600;
sp.ReadBufferSize = 40000;
sp.Encoding = MainForm.DefaultEncoding;
sp.Open();
}


```

TCP Open() :

```csharp
public void Open()
{
// Close if there is any idle connection
this.Close();

IPEndPoint ipep = new IPEndPoint(IPAddress.Parse(this.ipAddress), this.port);
client = new Socket(AddressFamily.InterNetwork,
SocketType.Stream, ProtocolType.Tcp);
client.ReceiveTimeout = 4500;
client.Connect(ipep);
}
```


Sending connection object and device info, matching with device via Compact Printer:

```csharp
MainForm.SetFiscalId(txtFiscalId.Text);

DeviceInfo serverInfo = new DeviceInfo();
serverInfo.Brand = "APOS"; //Max size 20
serverInfo.Model = "APOS NEW GEN" // //Max size 20
serverInfo.TerminalNo = txtFiscalId.Text.PadLeft(10, '0'); // Fiscal ID of the ECR. Length is 10
serverInfo.SerialNum  = CreateMD5(GetMBId()).Substring(0, 8); // Unique id of the External Device. Motherboard id or MAC address. Max length is 16
serverInfo.Version = new FileInfo(System.Reflection.Assembly.GetExecutingAssembly().Location).LastWriteTime.ToShortDateString(); // Software version. Max length is 20.

// For TCP connection, Set parameters were listed below for only TCP connection.
serverInfo.IP = System.Net.IPAddress.Parse(GetIPAddress());
serverInfo.IPProtocol = IPProtocol.IPV4;
serverInfo.Port = Convert.ToInt32(txtTcpPort.Text);

if (conn.IsOpen)
{
try
{
printer = new CompactPrinter();
printer.FiscalRegisterNo = fiscalId;
if (!printer.Connect(conn.ToObject(), serverInfo))
{
throw new OperationCanceledException("Eşleme yapılamadı");
}
}
catch (Exception ex)
{
Log();
throw ex;
}
Log();
CPResponse.Bridge = this;
}


```

Signing in cashier:

```csharp
// Cashier Id
int id = (int)nmrCashierNo.Value;

// Password
string password = txtPassword.Text;

try
{
ParseResponse(new CPResponse(bridge.Printer.SignInCashier(id, password)));
}
catch (System.Exception ex)
{
bridge.Log("Hata: " + ex.Message);
}
```

Starting document:

```csharp
CPResponse response;

if (cbxInvoice.Checked) // Checking for doc is invoice or receipt
{
response = new CPResponse(bridge.Printer.PrintDocumentHeader(vkn, amount, docType));

}
else
{
response = new CPResponse(bridge.Printer.PrintDocumentHeader());
}
```

Selling an saved item:

```csharp
CPResponse response = new CPResponse(bridge.Printer.PrintItem(pluNo, quantity, price, null, -1, -1));


```

Payment:

```csharp
int index = -1;

//PAYMENT TYPE
int paymentType = cbxPaymentType.SelectedIndex;

//IF PAYMENT IS FOREIGN CURRENCY OR CREDIT
if (cbxPaymentType.Text == "Döviz" || cbxPaymentType.Text == "Kredi")
{
//Index
index = cbxSubPayments.SelectedIndex;
}

//PAYMENT AMOUNT
decimal amount = nmrPaymentAmount.Value;

// SEND COMMAND
CPResponse response = new CPResponse(bridge.Printer.PrintPayment(paymentType, index, amount));


```

Closing sale document:

```csharp
CPResponse response = new CPResponse(bridge.Printer.CloseReceipt());
```

## 2.3.Error Codes

| **Error Code** | **Enum** | **Definition**  <br>*Detail* |
| --- | -------------------- | -------------------------------------------------------- |
| 1 | ERR\_DATA\_CORRUPT | Missing data (it should come up as length) <br>*Call function again*|
| 2 | ERR\_CRC | Data changed <br>*Call function again*|
| 3 | ERR\_INVALID\_STATE | Application state is not suitable <br>*ECR state is not support called function. For example: You cannot call PrintItem function in payment state, or you cannot call VoidReceipt if payment start.*|
| 4 | ERR\_INVALID\_CMD | Invalid command <br>*ECR model don't support called function.*|
| 5 | ERR\_INVALID\_PRM | Invalid parameter <br>*Given parameter of function is invalid.*|
| 6 | ERR\_OPERATION\_FAILED | Operation failed <br>*Call function again*|
| 7 | ERR\_CLEAR\_REQUIRED | Clear required after error <br>*ECR waits confirm from Cashier to continue current operation. Call ClearError function to continue. It occurs usually new paper plugged.*|
| 8 | ERR\_NO\_PAPER | No paper on printer <br>*ECR returns this error if there is no paper. If you get this error, check printer status until gets error code 7. After papers plugged (error code 7), you have to call ClearError function to continue.*|
| 9 | ERR\_MATCH\_ERROR | Could not match device <br>*You have to call authorised service for match ECR and PC.*|
|  ---  | --- | --- <br>*---*|
| 11 | ERR\_FM\_LOAD\_ERROR | Error occured when getting fiscal memory info <br>*ECR is blocked, Service intervention required.*|
| 12 | ERR\_FM\_REMOVED | Fiscal memory not connected <br>*ECR is blocked, Service intervention required.*|
| 13 | ERR\_FM\_MISMATCH | Fiscal Memory mismatch <br>*Service intervention required or if you get this error when connect to ECR, fiscal id which given as parameter differ from ECR's fiscal id.*|
| 14 | ERR\_NEW\_FM | Fiscal memory needs to format <br>*ECR is blocked, Service intervention required.*|
| 15 | ERR\_FM\_INIT | Error occured when formatting FM <br>*ECR is blocked, Service intervention required.*|
| 16 | ERR\_FM\_FISCALIZE | FM could not fiscalize <br>*ECR is blocked, Service intervention required.*|
| 17 | ERR\_FM\_DAILY\_LIMIT | Daily  Z limit <br>* This error occurs, if you exceed Z report count per a day. You have to wait next day to take Z report.*|
| 18 | ERR\_FM\_FULL | FM is full <br>*ECR is blocked, Service intervention required.*|
| 19 | ERR\_FM\_FORMATTED | FM formatted before <br>*ECR is blocked, Service intervention required.*|
| 20 | ERR\_FM\_CLOSED | FM closed <br>*ECR is blocked, Service intervention required.*|
| 21 | ERR\_FM\_INVALID | Invalid FM <br>*ECR is blocked, Service intervention required.*|
| 22 | ERR\_FM\_SAM\_CARD | Certificate could not getting SAM card <br>*ECR is blocked, Service intervention required.*|
|  ---  | --- | --- <br>*---*|
| 31 | ERR\_EJ\_LOAD | Error occured when getting EJ(Electronic journal) info <br>*Electronic journal may broke down. Service intervention required.*|
| 32 | ERR\_EJ\_REMOVED | EJ removed <br>*if electronic journal is removedi this error occurs. Plug electronic journal and call ClearError function.*|
| 33 | ERR\_EJ\_MISMATCH | EJ mismatch <br>*This error occurs if different ECR's EJ plugged.*|
| 34 | ERR\_EJ\_OLD | Old EJ (Only EJ reportsı) <br>*If old EJ plugged to ECR, this error occurs. You can only EJ reports if you get this error.*|
| 35 | ERR\_NEW\_EJ | New EJ, waiting for approval <br>*Confirm new EJ, call ClearError.*|
| 36 | ERR\_EJ\_ZREQUIRED | EJ could not change, Z report required <br>*To change EJ, you have to take Z Report. Last document have to Z report to pass new EJ.*|
| 37 | ERR\_EJ\_INIT | EJ could not initialize <br>*Plug different EJ.*|
| 38 | ERR\_EJ\_FULL | EJ is full <br>*You have to take Z Report and plug new EJ.*|
| 39 | ERR\_EJ\_FORMATTED | EJ formatted before <br>*Format new EJ.*|
|  ---  | --- | --- <br>*---*|
| 51 | ERR\_RCPT\_TOTAL\_LIMIT | Receipt limit has been exceeded <br>*If subtotal exceed receipt limit, this error occurs.*|
| 52 | ERR\_RCPT\_SALE\_COUNT | Sale count has been exceeded on receipt <br>*Max sale count is 128. You have close document after payment.*|
| 53 | ERR\_INVALID\_SALE | Invalid sale <br>*This error occurs if sale amount is zero.*|
| 54 | ERR\_INVALID\_VOID | Invalid void operation <br>*If there is no item to be voided, this error occurs.*|
| 55 | ERR\_INVALID\_CORR | Invalid correction operation <br>*If last item cannot be correct, this error occurs. For example you cannot correct payment.*|
| 56 | ERR\_INVALID\_ADJ | Invalid discount or fee <br>*Check you adjustment values. For example you cannot apply %100 discount.*|
| 57 | ERR\_INVALID\_PAYMENT | Invalid payment <br>*Check you payment parameters.*|
| 58 | ERR\_PAYMENT\_LIMIT | Payment limit has been exceeded <br>*Maximum payment count is 10, if you get this error, you have to pay remain total. ECR cannot allows partial payment if you get this error.*|
| 59 | ERR\_DAILY\_PLU\_LIMIT | Exceed daily sale <br>*Daily quantity total is 9999999 for same product. You have to take Z report for sell product which exceeded limit.*|
|  ---  | --- | --- <br>*---*|
| 71 | ERR\_VAT\_NOT\_DEFINED | VAT rate not defined before <br>*You have to define VAT rate firstly.*|
| 72 | ERR\_SECTION\_NOT\_DEFINED | Section not defined before <br>*You have to define section firstly.*|
| 73 | ERR\_PLU\_NOT\_DEFINED | PLU not defined before <br>*You have to define PLU firstly.*|
| 74 | ERR\_CREDIT\_NOT\_DEFINED | Invalid or missing credit payment info <br>*You have to define Credit firstly.*|
| 75 | ERR\_CURRENCY\_NOT\_DEFINED | Invalid or missing currency payment info <br>*You have to define foreign currency firstly.*|
| 76 | ERR\_EJSEARCH\_NO\_RESULT | No records were found on EJ <br>*Check parameters.*|
| 77 | ERR\_FMSEARCH\_NO\_RESULT | No records were found on FM <br>*Check parameters.*|
| 78 | ERR\_SUBCAT\_NOT\_DEFINED | Invalid sub-category <br>*You have to define sub category firstly.*|
| 79 | ERR\_FILESEARCH\_NO\_RESULT | No result were found on file search <br>*Check parameters.*|
|  ---  | --- | --- <br>*---*|
| 91 | ERR\_CASHIER\_AUTH | Insufficient cashier  authority <br>*You have to login as authorized cashier.*|
| 92 | ERR\_HAS\_SALE | FPU has sale  <br>*Ex: Vat rate cannot change if last document is not Z Report.*|
| 93 | ERR\_HAS\_RECEIPT | FPU has receipt, Z required <br>*Ex: Logo cannot change if last document is not Z Report.*|
| 94 | ERR\_NOT\_ENOUGH\_MONEY | Not enough cash on drawer <br>*Ex. If there is 20TL on cash drawer, you cannot give customer change 21 TL, or you cannot cash out 21 TL.*|
| 95 | ERR\_DAILY\_RCPT\_COUNT | Daily receipt limit has been exceeded <br>*You have to take Z Report. You cannot start new receipt.*|
| 96 | ERR\_DAILY\_TOTAL\_LIMIT | Daily TOTAL limit has been exceeded <br>*You have to take Z Report. You cannot start new receipt.*|
| 97 | ERR\_ECR\_NONFISCAL | ECR is not fiscal <br>*You have to fiscalize ECR, if you want to do fiscal operation.*|
|  ---  | --- | --- <br>*---*|
| 111 | ERR\_LINE\_LEN | Line length too long <br>*Check parameter.*|
| 112 | ERR\_INVALID\_VATRATE | Invalid VAT rate <br>*Define VAT rate.*|
| 113 | ERR\_INVALID\_DEPTNO | Invalid depertmant number <br>*Define department.*|
| 114 | ERR\_INVALID\_PLUNO | Invalid PLU number <br>*Define PLU.*|
| 115 | ERR\_INVALID\_NAME | Invalid definiton(product name, PLU name, section name,....) <br>*Check parameters.*|
| 116 | ERR\_INVALID\_BARCODE | Invalid barcode <br>*Check parameter.*|
| 117 | ERR\_INVALID\_OPTION | Invalid option <br>*Check parameter.*|
| 119 | ERR\_INVALID\_QUANTITY | Invalid quantity <br>*Check parameter.*|
| 120 | ERR\_INVALID\_AMOUNT | Invalid amount <br>*Check parameter.*|
|  ---  | --- | --- <br>*---*|
| 131 | ERR\_BLK\_COVER\_OPEN | Cover opened <br>*ECR is blocked, Service intervention required.*|
| 132 | ERR\_BLK\_FM\_MESH | FM mesh has damaged <br>*ECR is blocked, Service intervention required.*|
| 133 | ERR\_BLK\_HUB\_MESH | HUB mesh has damaged <br>*ECR is blocked, Service intervention required.*|
| 134 | ERR\_BLK\_Z\_REQUIRED | Z report required(After 24 hours) <br>*ECR waits confirm to take Z Report, call ClearError.*|
| 135 | ERR\_BLK\_EJ\_INVALID | Invalid EJ <br>*Plug EJ and restart ECR.*|
| 136 | ERR\_BLK\_NOT\ _LOAD\_CERTIFICATE | Certificates could not load <br>*ECR is blocked, Service intervention required.*|
| 137 | ERR\_BLK\_DT | Set date and time <br>*ECR is blocked, Service intervention required. Set date and time in service menu.*|
| 138 | ERR\_BLK\_DAILY\_FISCAL | Incompatible daily and FM <br>*ECR is blocked, Service intervention required. Clear daily memory in service menu.*|
| 139 | ERR\_BLK\_DB | Database error <br>*ECR is blocked, Service intervention required. Restore factory settings in service menu.*|
| 140 | ERR\_BLK\_LOG | Log error <br>*ECR is blocked, Service intervention required.*|
| 141 | ERR\_BLK\_SRAM | SRAM error <br>*ECR is blocked, Service intervention required.*|
| 142 | ERR\_BLK\_CERT\_MISMATCH | Incompatible certificate <br>*ECR is blocked, Service intervention required.*|
| 143 | ERR\_BLK\_VERSION | Version error <br>*ECR is blocked, Service intervention required.*|
| 144 | ERR\_BLK\_DAILY\_LOG\_OVER | Daily log limit has been exceeded <br>*ECR is blocked, Service intervention required.*|
| 145 | ERR\_BLK\_RESTART\_ECR | Re-start ECR <br>*Power off-on*|
| 146 | ERR\_BLK\_LOCK\_SIGN\_IN | Daily incorrect password has been exceeded by cashier or service <br>*Wait 24 hour and try to sign in locked cashier or log in different cashier. *|
| 148 | ERR\_BLK\_RETRY\_TO\_ CONNECT\_RAD | Could not connect to GIB server, try again <br>*Checks ECR internet connection and then call ClearError*|
| 170 | ERR_EFT_NOT_CONNECT | No EFT connection<br>*Check you EFT-POS connection, or if you didnt match ECR and EFT-POS you have to match devices in service menu.*|
| 171 | ERR_EFT_INVALID_STATE | EFT-POS state is invalid<br>*Check EFT-POS and then try again.*|
| 172 | ERR_EFT_INCORRECT_CARD | Invalid Credit Card <br>*Card is not supported for EFT-POS*|
| 173 | ERR_EFT_DIFFERENT_AMOUNT | Different amount is not supported <br>*You cannot change amount if you get card info.*|
| 174 | ERR_EFT_NO_PROVISION | No provision <br>*Check EFT-POS and try again.*|
| 175 | ERR_EFT_UNSUPPORTED _INSTALLMENT | Unsupported installment <br>*Try with EFT-POS payment with different installment.*|
| 176 | ERR_EFT_VOID_FAIL | Payment void error <br>*Payment cannot voided. Continue payment or close receipt.*|


Note: If error code is 0, operation is successful

## 2.4.Status Codes

| **Status Code** | **Enum** | **Definition** | **Allowed Functions**
| --- | --- | --- | --- |
| 1 | ST\_IDLE | ECR has no sale | New document, Take report, Cash In-Out, Programming, Service operations, Cashier In-Out
| 2 | ST\_SELLING | On selling (Ex: cannot get report) | Selling, Adjustment, Void Item, Void Receipt, Payment.
| 3 | ST\_SUBTOTAL |  Subtotal calculated. | Subtotal Adjustment, Void Receipt, Payment
| 4 | ST\_PAYMENT | Waiting for payment (ex: cannot sell) | Payment, Void Payment
| 5 | ST\_OPEN\_SALE | Receipt have to close. Payment is done. | Print remark line(s), Close Receipt
| 6 | ST\_INFO\_RCPT | On receiving info receipt | Print remark line(s), Close non-fiscal document.
| 7 | ST\_CUSTOM\_RCPT | On custom receipt mdoe | Print remark line(s), Close non-fiscal document.
| 8 | ST\_IN\_SERVICE | In service menu | Service operations, Exit Service
| 9 | ST\_SRV\_REQUIRED | Service required | Service entry
| 10 | ST\_LOGIN | Cashier login has not been done. | Cashier login
| 11 | ST\_NONFISCAL | ECR is not fiscal (Ex. EJ reports cannot get) | Non-fiscal document, Non-fiscal reports, Programming
| 12 | ST\_ON\_PWR\_RCOVR | there is a document which waiting for void | Void Receipt
| 13 | ST\_INVOICE | On invoice | Selling, Payment, Void Receipt
| 14 | ST\_CONFIRM\_REQUIRED | ECR waiting for confirm | ClearError()


## 3. Function Descriptions

### 3.1.Programming  

Customer has to set some settings to start selling. To change settings authorized cashier must be logging in. Authorized cashier id is 9. Other cashier only get settings but cannot set. Primary settings are listed below,
1- Logo
2- VAT
3- Department
4- PLU
5- Credit Info
6- Foreign Currency Info
7- Main/Sub Product Category
8- Cashier Info
9- Graphic Logo
10- End of Receipt Note

Other settings are important as well as listed above, but not oppose to selling.

Common error codes in Programming,

| [_Error Code_](#23error-codes) | Title 
| --- | --- | 
| 3	| ERR_INVALID_STATE	| 
| 5 | ERR_INVALID_PRM | 
| 91 | ERR_CASHIER_AUTH | 


#### 3.1.1. string SetLogo (int index, string line)

Sets logo on FPU

Parameters:

| _name_ | description | type
| --- | --- | ---
| _index | logo index. | Int(0-5) 
| _line | logo line | String(For FT202,Vx675 models max length is 32, FP300 model ECR allows 48 characters)

Return value:

    <ErrCode>|<Status>|<LogoLine>
Note: 5th index of logo line has to be VKN(Customer tax registration No)

Errors : 

| [_Error Code_](#23error-codes) | Title |
| --- | --- | 
| 93 | ERR_HAS_RECEIPT |
| 111 | ERR_LINE_LEN |


#### 3.1.2. string GetLogo (int index)

Gets logo on FPU

Parameters:

| _name_ | description | type
| --- | --- | ---
| index | logo index. | Int(0-5) 

Return value:

    <ErrCode>|<Status>|<LogoLine>


#### 3.1.3. string SetVATRate (int index, decimal vatRate)

Sets VAT rates.

Parameters:

| _name_ | description | type
| --- | --- | ---
| _index | VAT index. | Int(0-7) 
| _vatRate | VAT value | decimal(0-99)

Return value:

    <ErrCode>|<Status>|<VATRate>

Errors : 

| [_Error Code_](#23error-codes) | Title 
| --- | --- | 
| 92 | ERR_HAS_SALE |
| 112 | ERR_INVALID_VATRATE |

<br>

#### 3.1.3.1. string SetVATRate(int index, int taxRate)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.1.4. string GetVATRate (int index, decimal vatRate)

Gets VAT rates.

Parameters:

| _name_ | description | type
| --- | --- | ---
| _index | VAT index. | Int(1-8) 

Return value:

    <ErrCode>|<Status>|<VATRate>
    
#### 3.1.5. string SetDepartment (int id, string name, int vatId, decimal price, int weighable)  

Sets department. Department known as "Section" some platform. ECR doesn't allow to sales directly on VAT. Each VAT rates connect to Department. One to one or many to one releations can be. For example, Three department can related with same VAT rate. ECR also doesn't allow directly department sales if sales is making on PC. PC mode allow only PLU sales. PLU connects to department. Differeny PLUs can be connect same department.
 
Parameters:  

| _name_ | description | type |
| --- | --- | --- |
| _id_ | department id number | Int(1-8)
| _name_ | department name | String(20)
| _vatId_ | department vat id | Int(1-8)
| _price_ | price | Decimal Max(999.999,99)
| _weighable_ | weighable or not | Int (0 -> imponderable, 1 -> weighable)

Return value:

    <ErrCode>|<Status>|<Name>|<VatId>|<Price>|<Weighable>

Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------|---------------------------|
|    71     |    ERR_VAT_NOT_DEFINED    |
|    92     |    ERR_HAS_SALE           |
|    113    |    ERR_INVALID_DEPTNO     |
|    115    |    ERR_INVALID_NAME       |

<br>

#### 3.1.5.1. string SetDepartment(int id, string name, int vatId, int price, int weighable)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.1.6. string SetDepartment (int id, string name, int vatId, decimal price, int weighable, decimal limit)  

Has the same features as the upper function with a difference. Extra parameter "limit", sets maximum departmant sales amount for each sales row.

For Example:  Product unit price is 50. If you set its department limit to 500, you can sale maximum 10 pieces for each sales row.

Parameters:  

| _name_ | description | type |
| --- | --- | --- |
| _id_ | department id number | Int(1-8)
| _name_ | department name | String(20)
| _vatId_ | department vat id | Int(1-8)
| _price_ | price | Decimal Max(999.999,99)
| _weighable_ | weighable or not | Int (0 -> imponderable, 1 -> weighable)
| _limit_ | department limit | Decimal (999.999,99)

Return value:

    <ErrCode>|<Status>|<Name>|<VatId>|<Price>|<Weighable>|<Limit>

Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------|---------------------------|
|    71     |    ERR_VAT_NOT_DEFINED    |
|    92     |    ERR_HAS_SALE           |
|    113    |    ERR_INVALID_DEPTNO     |
|    115    |    ERR_INVALID_NAME       |

<br>

#### 3.1.6.1. string SetDepartment(int id, string name, int vatId, int price, int weighable, int limit)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>


#### 3.1.7. string GetDepartment (int  deptId)

Gets department info in given id  

Parameters:  

| _name_ | description | type |
| --- | --- | --- |
| _deptId_ | Department id to be receive from ECR | Int(1-8)

Return value:

    <ErrCode>|<Status>|<Name>|<VatId>|<Price>|<Weighable>
Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------|---------------------------|
|    113    |    ERR_INVALID_DEPTNO     |

#### 3.1.8. string SetCreditInfo (int id, string name)

Sets credit info. This payment generally uses if you payment taken from EFT-POS which is not connected with ECR.

Parameters:

| _name_ | description | type |
| --- | --- | --- |
| _id_ | credit id number | FP300,FT202: Int(0-7),  Vx675: Int(0-3)
| _name_ | credit name | String(15)

Return value:

    <ErrCode>|<Status>
Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|------------------------|
|    92           |    ERR_HAS_SALE        |
|    115          |    ERR_INVALID_NAME    |

#### 3.1.9. string GetCreditInfo(int id)

 Gets credit info in given id

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | credit id number | FP300,FT202: Int(0-7),  Vx675: Int(0-3)


Return value:

    <ErrCode>|<Status>|<CreditName>

#### 3.1.10. string SetCurrencyInfo (int id, string name, decimal exchangeRate)

Sets currency info.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | foreign currency id number | Int(0-3)
| _name_ | foreign currency name | String(15)
| _exchangeRate_ | exchange rate | Decimal(999.999,99)

Return value:

    <ErrCode>|<Status>|<CurrencyName>|<CurrencyExcRate>

Note:  Only FP300 model ECR allows to payment by foreign currency.

Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|--------------------------|
|    92           |    ERR_HAS_SALE          |
|    115          |    ERR_INVALID_NAME      |
|    120          |    ERR_INVALID_AMOUNT    |

<br>

#### 3.1.10.1. string SetCurrencyInfo(int id, string name, int exchangeRate)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.1.11. string GetCurrencyInfo(int id)

 Gets currency info in given id

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | foreign currency id number | Int(0-3)

Return value:

    <ErrCode>|<Status>|<CurrencyName>|<CurrencyExcRate>


Note:  Only FP300 model ECR allows to payment by foreign currency.

#### 3.1.12. string SetMainCategory (int id, string name)

Sets main category. Main group info of products. 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | category id | Int(1-50)
| _name_ | category name | String(20)

Return value:

    <ErrCode>|<Status>|<MainCategoryName>
Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|------------------------|
|    93           |    ERR_HAS_RECEIPT     |
|    115          |    ERR_INVALID_NAME    |

Note: This property is not necessary for sales. 

#### 3.1.13. string GetMainCategory (int  mainCatId)

Gets main category info in given id. Main group info of products. 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _mainCatId_ | Main category id number | Int(1-50)

Return value:

    <ErrCode>|<Status>|<MainCatId>|<MainCategoryName>

Note: This property is not necessary for sales. 

#### 3.1.14. string SetSubCategory (int id, string name, int mainCatId)

Sets sub category. Sub group info of products. Each sub category related with one main category.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | category id | Int(1-250)
| _name_ | category name | String(20)
| _mainCatId_ | main category id | Int(1-50)

Return value:

    <ErrCode>|<Status>|<SubCatName>|<MainCatId>
    
Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|------------------------|
|    93           |    ERR_HAS_RECEIPT     |
|    115          |    ERR_INVALID_NAME    |

Note: This property is not necessary for sales. 

#### 3.1.15. string GetSubCategory (int  subCatId)

Gets sub category info in given id. Sub group info of products. Each sub category related with one main category.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _subCatId_ | Sub-Category id number | Int(1-250)

Return value:

    <ErrCode>|<Status>|<Id>|<Name>|<MainCategoryId>

Note: This property is not necessary for sales. 

#### 3.1.16. string SaveCashier (int cashierId, string cashierName, string cashierPass)

Saves cashier.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _cashierId_ | cashier id number | Int(1-9)
| _cashierName_ | cashier name | String(15)
| _cashierPass_ | cashier password | String(6)

Return value:

    <ErrCode>|<Status>|<CashierName>

Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|------------------------|
|    115          |    ERR_INVALID_NAME    |

#### 3.1.17. string GetCashier (int  cashierId)

Gets cashierinfo in given id

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _cashierId_ | cashier id number to get | Int(1-9)

Return value:

    <ErrCode>|<Status>|<CashierName>

#### 3.1.18. string SaveProduct (int pluNo, string productName, int deptId, decimal price, int weighable, string barcode, int subCatId)

Saves product in ECR

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _pluNo_ | product id number. This number must be unique | Int(1-200000)
| _productName_ | product name | String(20)
| _deptId_ | department id number | Int(1-8)
| _price_ | product price | Decimal(999.999,99)
| _weighable_ | weighable or not (1 or 0) | 0,1
| _barcode_ | product barcode, optional | String(15)
| _subCatId_ | sub-category id number, optional | Int(1-250)

Return value:

    <ErrCode>|<Status>

Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|-------------------------------|
|    72           |    ERR_SECTION_NOT_DEFINED    |
|    92           |    ERR_HAS_SALE               |
|    113          |    ERR_INVALID_DEPTNO         |
|    114          |    ERR_INVALID_PLUNO          |
|    115          |    ERR_INVALID_NAME           |
|    116          |    ERR_INVALID_BARCODE        |

<br>

#### 3.1.18.1. string SaveProduct(int productId, string productName, int deptId, int price,int weighable, string barcode, int subCatId)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.1.19. string GetProduct (int pluNo)

Gets product in given plu number

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _pluNo_ | product PLU number, id  | Int(1-200000)

Return value:

    <ErrCode>|<Status>|<DepartmentName>|<DepartmentId>|<Price>|<Weighable>|<Barcode>|<SubCategoryId>

Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|-------------------------------|
|    114          |    ERR_INVALID_PLUNO          |

#### 3.1.20. string LoadGraphicLogo (System.Drawing.Image imageObject)

Loads graphical logo

Parameters:

| _name_ | description | type |
| --- | --- | --- |
| _imageObject_ | image object to load | Monochrome bitmap(Width:570px, Height:120px) |

Return value:

    <ErrCode>|<Status>
 
 Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|-------------------------------|
|      6          |    ERR_OPERATION_FAILED       |

#### 3.1.21. string SaveProgramOptions (int  progName, string  progValue)

Saves program option value

Parameters:

| _name_ | description | type |
| --- | --- | --- |
| _progName_ | ECR options |enum number having the following meanings: <br>0 : Cutter<br>1 : Pay with EFT<br>2 : Receipt Limit<br>3 : Graphic Logo<br>4 : Receipt Barcode 
| _progValue_ | program value | Int

Return value:

    <ErrCode>|<Status>|<ProgramOptionValue>

 Errors:

| [_Error Code_](#23error-codes) | Title |
|-----------------|-------------------------------|
|      117        |    ERR_INVALID_OPTION         |

#### 3.1.22. string GetProgramOptions (int  progName)

Gets program option value

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _progName_ | ECR options |enum number having the following meanings: <br>0 : Cutter<br>1: Pay with EFT<br>2 : Receipt Limit<br>3 : Graphic Logo<br>4 : Receipt Barcode 

Return value:

    <ErrCode>|<Status>|<ProgramOptionValue>

#### 3.1.23. string GetEndOfReceiptNote (int  index)

Gets notes which programmed to end of receipt on ECR.
   
Parameters:

| _name_ | description | type
| --- | --- | --- |
| _index_ | line index | int(1-6)

Return value:

    <ErrCode>|<Status>|<Line>    

#### 3.1.24. string SetEndOfReceiptNote (int  index, string line)

Sets end of receipt note lines to ECR.
   
Parameters:

| _name_ | description | type
| --- | --- | --- |
| _index_ | line index | int(1-6)
| _line_ | line | string(Length max : FP300-> 48, FT202,Vx675-> 32 )

Return value:

    <ErrCode>|<Status>|<Line>

    
    
### 3. 2.Sale

#### 3.2.1. string PrintDocumentHeader ()

Starts fiscal receipt.

Return value:

    <ErrCode>|<Status>|<ReceiptNo>
Errors:

| [_Error Code_](#23error-codes)   | Title                      |
|-----------------------------------|----------------------------|
|    3                              |    ERR_INVALID_STATE       |
|    20                             |    ERR_FM_CLOSED           |
|    91                             |    ERR_CASHIER_AUTH        |
|    38                             |    ERR_EJ_FULL             |
|    95                             |    ERR_DAILY_RCPT_COUNT    |

#### 3.2.2. string PrintDocumentHeader (string tckn_vkn, decimal amount, int docType)

Starts info receipt. 

Info receipts prints on ECR for the following reason,

Sales application can not get payment directly over EFT-POS. If Info receipt -prepared by sales application- has EFT payment, sales application starts the info receipt for taking EFT Payment over ECR. 
 
Vendors need info receipts for following reasons, 

 1. If Receipt subtotal exceeds the receipt limit, receipt type must be Invoice, E-Invoice and E-Archive. Current receipt limit is 900,00TL in Turkey. 
 2. If customer wants to invoice for its company and its company subject to e-Invoice, cashier have to start e-Invoice.
 3. Customers may want to e-Archive instead of Invoice.
 4. If Customers want to pay by food payment card such as SODEXO, cashier has to start Food Receipt.  This document doesnot includes VAT. Food payment cards pass only food restaurant.
 5. Oto parks have to start park ticket. 
 6. If customer wants to pay goods price before shop it(to reserve it), cashier prepare Advenced payment document.

DocType:
 1. Invoice : Sales application prepares also invoice document paper on slip printer. 
 2. E-Invoce : Electronic Invoice prepared for commercial company
 3. E-Archive :  Electronic Document for customer non-commercial.
 4. Food Receipt : For get payment by food payment card.
 5. Park Ticket : Uses otopark.
 6. Advanced Payment : Customer pay goods price to reserve it.

NOTE: TCKN no must be 11 digits, VKN no must be 10 digits

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _tckn_vkn_ | Customer TCKN or VKN no (It is necessary if document type 1,2,3 , other documents don't require)| String(11)
| _amount_ | Info receipt amount (It is necessary if document type 4,5,6 , other documents don't require)| Decimal(999.999,99)
| _docType_ | document type ID| Int(1-6)

Return value:

    <ErrCode>|<Status>|<DocumentNo> 


Errors:

| [_Error Code_](#23error-codes)    | Title                      |
|-----------------------------------|----------------------------|
|    3                              |    ERR_INVALID_STATE       |
|    20                             |    ERR_FM_CLOSED           |
|    91                             |    ERR_CASHIER_AUTH        |
|    38                             |    ERR_EJ_FULL             |
|    95                             |    ERR_DAILY_RCPT_COUNT    | 

<br>

#### 3.2.2.1. string PrintDocumentHeader(string tckn_vkn, int amount, int docType)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.3. string PrintDocumentHeader (int docType, string tckn_vkn, string docSerial, DateTime docDateTime)

Starts invoice, e-invoice, e-archive

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _tckn_vkn_ | Customer TCKN or VKN no (It is necessary if document type 1,2,3 , other documents don't require)| String(11)
| _docType_ | document type ID| Int(1-6)
| _docSerial_ | document serial | string(11)
| _docDateTime_ | document issue date | DateTime

DocType:
 1. Invoice : Sales application prepares also invoice document paper on slip printer. 
 2. E-Invoce : Electronic Invoice prepared for commercial company
 3. E-Archive :  Electronic Document for customer non-commercial.
 
Return value:

    <ErrCode>|<Status>|<DocumentNo> 


Errors:

| [_Error Code_](#23error-codes)    | Title                      |
|-----------------------------------|----------------------------|
|    5                              |    ERR_INVALID_PRM         |
|    71                             |    ERR_VAT_NOT_DEFINED     |
|    95                             |    ERR_DAILY_RCPT_COUNT    | 

#### 3.2.4. string PrintAdvanceDocumentHeader (string tckn, string name, decimal amount)

Prints advance document

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _tckn_ |  Customer TCKN or VKN no (It is necessary if document type 1,2,3 , other documents don't require)| String(11) 
| _name_ | Customer name | String(22)
| _amount_ | Advance amount | decimal(999.999,99)

Return value:

    <ErrCode>|<Status>|<DocumentNo> 


Errors:

| [_Error Code_](#23error-codes)    | Title                      |
|-----------------------------------|----------------------------|
|    5                              |    ERR_INVALID_PRM         |
|    71                             |    ERR_VAT_NOT_DEFINED     |
|    95                             |    ERR_DAILY_RCPT_COUNT    | 

<br>

#### 3.2.4.1. string PrintAdvanceDocumentHeader(string tckn, string name, int amount)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.5. string PrintCollectionDocumentHeader (string invoiceSerial, DateTime invoiceDate, decimal amount, string subscriberNo, string institutionName, decimal comissionAmount)

Prints collection document

| _name_ | description | type
| --- | --- | --- |
| _invoiceSerial_ | document serial alfa-numeric number | string(11)
| _invoiceDate_ | document issue date | Datetime
| _amount_ | document amount to pay | Decimal(999.999,99)
| _subscriberNo_ | whom the collection belongs | string(15)
| _instutionName_ | instution name that creates collection | string(22)
| _comissionAmount_ | comission amount | Decimal(9.999,99)

Return value:

    <ErrCode>|<Status>|<DocumentNo> 


Errors:

| [_Error Code_](#23error-codes)    | Title                      |
|-----------------------------------|----------------------------|
|    5                              |    ERR_INVALID_PRM         |
|    71                             |    ERR_VAT_NOT_DEFINED     |
|    95                             |    ERR_DAILY_RCPT_COUNT    | 

<br>

#### 3.2.5.1. string PrintCollectionDocumentHeader(string invoiceSerial, DateTime invoiceDate, int amount, string subscriberNo, string institutionName, int comissionAmount)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.6. string PrintFoodDocumentHeader ()

Starts food document

Return value:

    <ErrCode>|<Status>|<DocumentNo> 


Errors:

| [_Error Code_](#23error-codes)    | Title                      |
|-----------------------------------|----------------------------|
|    71                             |    ERR_VAT_NOT_DEFINED     |
|    95                             |    ERR_DAILY_RCPT_COUNT    | 

#### 3.2.7. string PrintParkDocument (string plate, DateTime entrenceDate)

Prints car parking document

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _plate_ | car plate | string(11)
| _entranceDate_ | car entrance date |DateTime

Return value:

    <ErrCode>|<Status>|<DocumentNo> 


Errors:

| [_Error Code_](#23error-codes)    | Title                      |
|-----------------------------------|----------------------------|
|    5                              |    ERR_INVALID_PRM         |
|    71                             |    ERR_VAT_NOT_DEFINED     |
|    95                             |    ERR_DAILY_RCPT_COUNT    | 

#### 3.2.8. string PrintItem (int PLUNo, decimal quantity, decimal amount, string name, int deptId, int weighable)

Prints sale item

NOTE: "deptId", "amount", "name", "weighable" parameters are not neccessary while selling a PLU item(if item has already saved before). Send "-1" value instead of them(name->null). So compact printer does not send a value as deparment id.
 You can save an item while selling with this function at same time on programability mode. You can send their own value on parameters;

"name" -> string
"deptId" -> int
"amount" -> decimal
"weighable" -> if weigable 1 or not 0


Parameters:

| _name_ | description | type
| --- | --- | --- |
| _PLUno_ | The PLU number of  item | Int (1-200000)
| _quantity_ |  Item's quantity | Decimal(999,99)
| _amount_ | The amount of  item, optional | Decimal(999999,99) 
| _name_ | The name of  item, optional | String(20)
| _deptId_ | The department id of  item, optional  | Int(1-8)
| _weighable_ | Item is weighable or not, optional| Int(0-1)

Return value:

    <ErrCode>|<Status>|<SubTotal>

Errors:

| [_Error Code_](#23error-codes)   | Title                         |
|-----------------------------------|-------------------------------|
|    3                              |    ERR_INVALID_STATE          |
|    51                             |    ERR_RCPT_TOTAL_LIMIT       |
|    52                             |    ERR_RCPT_SALE_COUNT        |
|    53                             |    ERR_INVALID_SALE           |
|    59                             |    ERR_DAILY_PLU_LIMIT        |
|    72                             |    ERR_SECTION_NOT_DEFINED    |
<br>

#### 3.2.8.1. string PrintItem(int PLUNo, int quantity, int amount, string name, string barcode, int deptId, int weighable)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.9. string PrintDepartment (int deptId, decimal quantity, decimal amount, string name, int weighable)

Prints sale item

Parameters:

| _name_ | description | type
| --- | --- | --- |
| deptId | department ID  | int(1-8)  |
| quantity | item quantity | decimal(999,99) |
| amount | item amount  | decimal(999999,99) |
| name | item name | string(20) |
| weighable | item is weighable or not, optional | int(0-1) |

Return value:

    <ErrCode>|<Status>|<SubTotal>

Errors:

| [_Error Code_](#23error-codes)   | Title                       |
|-----------------------------------|-----------------------------|
|    3                              |    ERR_INVALID_STATE        |
|    51 							|	 ERR_RCPT_TOTAL_LIMIT	  |
|    52                             |    ERR_RCPT_SALE_COUNT      |
|    53                             |    ERR_INVALID_SALE         |
|    59                             |    ERR_DAILY_PLU_LIMIT      |
|    60                             |    ERR_OVER_DEPT_LIMIT      |
|    72                             |    ERR_SECTION_NOT_DEFINED  |
|    73                             |    ERR_PLU_NOT_DEFINED      |
|    96                             |    ERR_DAILY_TOTAL_LIMIT    |
|    119                            |    ERR_INVALID_QUANTITY     |
|    120                            |    ERR_INVALID_AMOUNT       |

<br>

#### 3.2.9.1.  string PrintDepartment(int deptId, int quantity, int amount, string name, int weighable)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.10. string PrintAdjustment (int adjustmentType, decimal amount, int percentage)

Apply adjustment to last item and print adjusted value. Last item can be Sale item or Subtotal.
If last item is sale item, apply adjusment only last sale item. If last item is subtotal, apply adjusment all sold items. 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| adjustmentType | adjustment type | 0 : Fee<br>1 : Percent Fee<br>2 : Discount<br>3: Percent Discount |
| amount | amount of adjustment if adjustment type is 0 or 2| Decimal(999999,98)
| percentage | percentage value if adjustment type is 1 or 3 | Int(1-99)

Return value:

    <ErrCode>|<Status>|<SubTotal>

Errors:

| [_Error Code_](#23error-codes)   | Title                       |
|-----------------------------------|-----------------------------|
|    3                              |    ERR_INVALID_STATE        |
|    56                             |    ERR_INVALID_ADJ          |
|    52                             |    ERR_RCPT_SALE_COUNT      |
|    51                             |    ERR_RCPT_TOTAL_LIMIT     |
|    96                             |    ERR_DAILY_TOTAL_LIMIT    |

<br>

#### 3.2.10.1. string PrintAdjustment(int adjustmentType, int amount, int percentage)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.11. string Correct ()

Corrects last operation on document(sale, adjustment)

Parameters:Return value:

    <ErrCode>|<Status>|<SubTotal>
    
Errors:

| [_Error Code_](#23error-codes)   | Title                     |
|-----------------------------------|---------------------------|
|    3                              |    ERR_INVALID_STATE      |
|    52                             |    ERR_RCPT_SALE_COUNT    |
|    55                             |    ERR_INVALID_CORR       |

#### 3.2.12. Void Operations 
##### 3.2.12.1. string Void (int PLUNo, decimal quantity)

Voids a sold item on document

Parameters:
| _name_ | description | type
| --- | --- | --- |
| PLUNo | PLU number of fiscal item | Int(1-200000)
| quantity | quantity of fiscal item | Decimal(999,99)

Return value:

    <ErrCode>|<Status>|<SubTotal>

Errors:

| [_Error Code_](#23error-codes)   | Title                     |
|-----------------------------------|---------------------------|
|    3                              |    ERR_INVALID_STATE      |
|    52                             |    ERR_RCPT_SALE_COUNT    |
|    54                             |    ERR_INVALID_VOID       |
|    73                             |    ERR_PLU_NOT_DEFINED    |

<br>

##### 3.2.12.2. string Void(int PLUNo, int quantity)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

##### 3.2.12.3. string VoidDepartment (int deptId, string deptName, decimal quantity)

Voids a sold item on document

Parameters:
| _name_ | description | type
| --- | --- | --- |
| _deptId_ | departman id number | int(1-8)
| _deptName_ | departman name | string(20)
| _quantity_ | quantity to void | decimal(999,99)

Return value:

    <ErrCode>|<Status>|<SubTotal>

<br>

##### 3.2.12.4. string VoidDepartment(int deptId, string deptName, int quantity)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

##### 3.2.12.5. string VoidByLineNr(int lineNumber)

It allows to void an sale by giving line number. For example, there are 3 items sold in the document, assume that this items belong to same department.

```
ITEM A     %1        *1.20
ITEM B     %1        *1.50
ITEM C     %1        *1.80
```

If "ITEM B" is required Void, then use this function by setting "lineNumber" parameter as "2". Because it is located in line 2.
Each receipt operaiton represents a line. Another example, assume you voide item b and do 2 more sales as follows;

```
ITEM A     %1        *1.20
ITEM B     %1        *1.50
ITEM C     %1        *1.80
VOID
    ITEM B %1       *-1.50
ITEM D     %1        *1.90
ITEM E     %1        *2.10
```

If you want to void ITEM E, use this function by setting "lineNumber" parameter as "6".

Parameters:
| _name_ | description | type
| --- | --- | --- |
| _lineNumer_ | order number of the operation | int(1-number of lines in current document)
Return value:

    <ErrCode>|<Status>|<SubTotal>

Restrictions:
 - Only T300 model supports this functionality

<br>

#### 3.2.13. Reserved for future use

#### 3.2.14. string PrintSubtotal (bool hardcopy)

Prints or gets subtotal of current document.


Parameters:
| _name_ | description | type
| --- | --- | --- |
| harcopy | prints subtotal or not | boolean(true: prints subtotal otherwise not)

Return value:

    <ErrCode>|<Status>|<SubTotal>|<PaymentAmount>

Errors:

| [_Error Code_](#23error-codes)   | Title                     |
|-----------------------------------|---------------------------|
|    3                              |    ERR_INVALID_STATE      |

#### 3.2.15. string PrintPayment (int paymentType, int index, decimal paidTotal)

Keeps payment until payment amount equals to subtotal. If payments total equals to subtotal, all payment printed together. Sales application can void payment if payments has not printed.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _paymentType_ | type of payment |0 : Cash<br>1 : Credit<br>2 : Check<br>3: Foreign Currency|
| _index_ | payment index, Used for payment type 1(Credit) and 3(Foreign currency). For Credit payment, this parameter represents credit's sub types such as WORLD, BONUS etx. For Foreign currency payment, this parameter represents currency's sub type such as DOLLAR, EURO, STERLIN etc. | Int(Max defined credit count or max defined foreign currency)
| _paidTotal_ | payment amount | Decimal(999999,99)

Return value:

    <ErrCode>|<Status>|<SubTotal>|<PaidTotal>

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    57                             |    ERR_INVALID_PAYMENT         |
|    58                             |    ERR_PAYMENT_LIMIT           |
|    74                             |    ERR_CREDIT_NOT_DEFINED      |
|    75                             |    ERR_CURRENCY_NOT_DEFINED    |
|    94                             |    ERR_NOT_ENOUGH_MONEY        |

<br>

#### 3.2.15.1. string PrintPayment(int paymentType, int index, int paidTotal)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.16. string GetEFTCardInfo (decimal amount);

To get Credit card info before EFT payment, this function called.  

Parameters:

| _name_ | description | type
| --- | --- | --- |
| amount | requested payment amount  | Decimal(999999,99) |

Return value:

	<ErrCode>|Status>|<Hgnccid>|<Hgnccname>|<CardHolderName>|<CardNumber>|<DiscountEnable>

| _name_         | description                                                                                            | type                |
|----------------|--------------------------------------------------------------------------------------------------------|---------------------|
|  Hgnccid       | HUGIN Id of card type. Sales application can saparete card type with this id.                          | Int(8)              |
| Hgnccname      | Card Name such as WORLD, MAXIMUM, GARANTİ PLAY                                                         | String(20)          |
| CardHolderName | Card holder name                                                                                       | String(20)          |
| CardNumber     | BIN of Card                                                                                            | String(16)          |
| DiscountEnable | To continue payment with this card, payment amount can be different when GetEFTAuthorisation() called if this value true. | boolean(true/false) |


Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    74                             |    ERR_CREDIT_NOT_DEFINED      |
|    172                            |    ERR_EFT_INCORRECT_CARD      |

#### 3.2.17. string GetEFTAuthorisation (decimal amount, int installment, string cardNumber)

Takes payment from EFT-POS. To use this function, EFT-POS has to interated with ECR. EFT payment printed after payment total equals to subtotal.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| amount | requested payment amount  | Decimal(999999,99) |
| installment | The number of installments selected by sales application| Int(99) |
| cardNumber | First six characters of card number which get by GetCardInfo() function. This field is _optional_. |  String(6) |

Return value:

	<ErrCode>|Status>|<Subtotal>|<ProvisionID>|<Amount>|<AppliedInstallment>|<AcquirerId>|<BIN>|<IssuerId>|<SubOperationType>|<BatchNo>|<StanNo>|<TotalPaidAmount>
	
| _name_             | description                  | type               |
|--------------------|------------------------------|--------------------|
| Subtotal           | Subtotal of document         | Decimal(999999,99) |
| ProvisionID        | Provision id of transaction  | Int                |
| Amount             | Amount which is paid by EFT   | Decimal(999999,99) |
| AppliedInstallment | The number of installments which is applied to payment. Installments number may be different from given value as parameter because some bank application allows only entering installments number on EFT-POS.          | Int(99)            |
| AcquirerId         | Acquirer bank id             | String(3)          |
| BIN                | First six characters of card | String(6)          |
| IssuerId           | Issuer bank id             | String(3)          |
| SubOperationType   | Sub-Operation type id as enum (It returns only Vx675 model integration. On the rest of models, returns 0)          | Int(3)          |
| BatchNo            | EFT Payment batch number    | Int(3)  |
| StanNo             | EFT Payment standing number| Int(3) |
 TotalPaidAmount|Total paid amount of document| Decimal(999999,99) |


SUB-OPERATION TYPES:<br>
{<br>
SATIS = 1, "Sale"<br>
YBELGE = 10, "New document"<br>
TAKSITLI_SATIS = 04, "Installment sales"<br>
VADE_FARKLI_SATIS = 16, "Maturity different sales "<br>
E_IADE = 20, "return document"<br>
KISMI_IADE = 22,"partial return document"<br>
KONTOR_SATIS = 13, "credits sale"<br>
PUAN_SORGU = 14, "point query"<br>
KK_BORC_ODEME = 05, "credit card debt payment"<br>
PREPAID_NAKIT_YUKLEME = 29, "pre-paid cash load"<br>
PREPAID_KARTLI_YUKLEME = 30, "pre-paid loading with payment card"<br>
CASHBACK = 12, "cash back"<br>
}<br>


Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    57                             |    ERR_INVALID_PAYMENT         |
|    58                             |    ERR_PAYMENT_LIMIT           |
|    74                             |    ERR_CREDIT_NOT_DEFINED      |

#### 3.2.18. string SaveCardInfoList (string[] cardList)

Saves BIN list

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _cardList_ | list of card info | Array(string(ccid+ccname+bin)) 

Return value:

    <ErrCode>|<Status>
    
| [_Error Code_](#23error-codes)    | Title                          |
|-----------------------------------|--------------------------------|
|    1                              |    ERR_DATA_CORRUPT            |
|    3                              |    ERR_INVALID_STATE           |
|    5                              |    ERR_INVALID_PRM             |

#### 3.2.19. string VoidEFTPayment (int acquierID, int batchNo, int stanNo)

Voids payment that done by EFT-POS. This function allows void all amount of payment which paid by credit card after receipt closed.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _acquierID_ | Acquier id is a bank institution that processes credit or debit card payments. Before the void payment, Sales application should get  bank application list from EFT device with calling GetBankListOnEFT() and then Operator choses the bank application that process void operation. | int(9999)
| _batchNo_ | slip batch no which writes on slip. Operator enters this value according to slip copy. | int(9999)
| _stanNo_ | slip stan(sequnece) no which writes on slip. Operator enters this value according to slip copy. | int(9999)

Return value:

    <ErrCode>|<Status>|<Amount>|<AcquierID>|<IssuerID>|<CardNumber>

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    5                              |    ERR_INVALID_PRM             |
|    176                            |    ERR_EFT_VOID_FAIL           |

#### 3.2.20. string RefundEFTPayment (int acquierID, decimal amount)

Starts refund operation on EFT-POS. This function allows to partial refund of credit card payment after receipt is closed.


Parameters:

| _name_ | description | type
| --- | --- | --- |
| _acquierID_ | Acquier id is a bank institution that processes credit or debit card payments. Before the refund partial payment amount, Sales application should get bank application list from EFT device with calling GetBankListOnEFT() and then Operator choses the bank application that process void operation. | int(9999)
| _amount_  | amount of refund operation  | decimal(999999,99)

Return value:

    <ErrCode>|<Status>|<Amount>|<AcquierID>|<IssuerID>|<CardNumber>


Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    5                              |    ERR_INVALID_PRM             |
|    177                            |    ERR_EFT_RETURN_FAIL         |

#### 3.2.21. string  GetEFTSlipCopy (int acquierID, int batchNo, int stanNo, int zNo, int receiptNo)

Gets EFT slip copy. You can get with batch no & stan no or Z no & receipt no parameters. Acquier id area is neccesary both.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _acquierID_ | Bank acquier id on pos bank list | int(9999)
| _batchNo_ | slip batch no | int(9999)
| _stanNo_ | slip stan no | int(9999)
| _zNo_ | slip Z number | int(999)
| _receiptNo_ | slip document no | int(9999) 

Return value:

    <ErrCode>|<Status>

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    5                              |    ERR_INVALID_PRM             |
|    177                            |    ERR_EFT_RETURN_FAIL         |

#### 3.2.22. string GetBankListOnEFT ()

Gets bank list on EFT-POS

string BankInfo = acquierID(4) + bankName

Return value:

    <ErrCode>|<Status> |<BankInfo_1>|<BankInfo_2>|<BankInfo_3>|......|<BankInfo_N> 

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    5                              |    ERR_INVALID_PRM             |
|    177                            |    ERR_EFT_RETURN_FAIL         |

#### 3.2.23. string GetSalesInfo ()

Gets sales info

Return value:

    <ErrCode>|<Status> |<DocumentNo>|<ZNo>|<DocumentType>|<Date>|<Time>|<Subtotal>|
    payments(<PaymentType>|<PaymentIndex>|<Amount>|<Note>)

DocumentType list:
 0. z report
 1. Receipt
 2. Receipt voided
 3. Info receipt, like x report, departments report
 4. like financial report
 5. like ej periodic report
 6. Receipt voided after power down
 7. non fiscal reports
 8. not in use,
 9. voided nonfiscal document,
10. Invoice document
11. e-archive or e-invoice
12. voided e-archive or e-invoice

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |

#### 3.2.24. string VoidPayment (int paymentSequenceNo)

Voids payment if there is unpaid amount. Payments must be not printed.

Parameters:

| _name_ | description | type
| --- | --- | --- |
|paymentSequenceNo| Sequence number of payment which sent. Sequence starts from zero so first payment index is zero | Int(0-8)|

Return value:

    <ErrCode>|<Status>

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |
|    54                             |    ERR_INVALID_VOID            |
|    176                            |    ERR_EFT_VOID_FAIL           |

#### 3.2.25. string CloseReceipt (bool slipCopy)

Closes receipt

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _slipCopy_ | If there is a EFT-POS payment in payments, ECR prints EFT payment slips after receipt closed. | boolean(true; prints EFT-POS payment slip copy otherwise don't). 

Return value:

    <ErrCode>|<Status>|<ReceiptNumber>


Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |

#### 3.2.26. string VoidReceipt ()

Voids receipt

Return value:

    <ErrCode>|<Status>|<ReceiptNumber>

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |

#### 3.2.27. string PrintReceiptBarcode (string barcode)

Prints barcode on receipt footer. Barcode format is code128. Only one barcode can print for each receipt. This function is supported only FP300 model.

Parameters:

| _name_ | description | type |
| --- | --- | --- |
| _barcode_ | barcode to print | String(17)|

Return value:

    <ErrCode>|<Status>

Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |


#### 3.2.28. string PrintRemarkLine (string[]  lines)

Prints remark lines. Supported states  for print remark are SELLING and OPEN_SALE. 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _lines_ | line to print | String Array(Line length: FP300-> 45, FT202,Vx675-> 29)

Return value:

    <ErrCode>|<Status>


Errors:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE           |

#### 3.2.29. string PrintJSONDocument (string jsonStr)

Prints JSON Object string as a sale document. You have to sign in with Cashier 9 because products saved when selling.  

HUGIN JSON PLU Sale Document Object:

```csharp
	
	enum PaymentType
	{
		CASH,
		CREDIT,
		CHECK,
		F_CURRENCY
	}
	enum AdjustmentType : sbyte
	{
		FEE,
		PERCENT_FEE,
		DISCOUNT,
		PERCENT_DISCOUNT
	}
	
	class Adjustment
    {
        public AdjustmentType Type = AdjustmentType.Discount;
        public decimal Amount = 0m;
        public int percentage = 0;
        public string NoteLine1;
        public string NoteLine2;
    }
    class PaymentInfo
    {
        public PaymentType Type = 0;
        public int Index = 0;
        public decimal PaidTotal = 0.00m;
    }
    class JSONItem
    {
        public int Id;
        public decimal Quantity;
        public decimal Price;
        public string Name;
        public string Barcode;
        public int DeptId;
        public int Status;
        public Adjustment Adj = null;
        public string NoteLine1;
        public string NoteLine2;
    }
	class EndOfReceipt
	{
		public bool CloseReceiptFlag = true;
		public bool BarcodeFlag = false;
		public string Barcode;	
	} 
	
    class JSONDocument
    {
        public List<JSONItem> FiscalItems = new List<JSONItem>();
        public List<Adjustment> Adjustments = new List<Adjustment>();
        public List<PaymentInfo> Payments = new List<PaymentInfo>();
        public List<String> FooterNotes = new List<string>();
    }
```
NOTE : NoteLine1 and NoteLine2  areas on JSONItem and Adjustment, only used for PrintJSONDocumentDeptOnly and  PrintSalesDocument funcs.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _jsonStr_ | json object| string |

Sample JSON;

```
   {
	"FiscalItems":[{
	"Id":13,
	"Quantity":1.0,
	"Price":11.0,
	"Name":"LIPTON ÇAY",
	"DeptId":1,
	"Status":0,
	"Adj":null,
	"NoteLine1":"DEMLIK POŞET"
	},{
	"Id":7,
	"Quantity":25.0,
	"Price":0.70,
	"Name":"YUMURTA",
	"DeptId":3,
	"Status":0,
	"Adj":{"Type":3,"Amount":-0.88,"percentage":5},
	"NoteLine1":"DOĞAL KÖY YUMURTASI"
	},{
	"Id":9,
	"Quantity":2.0,
	"Price":1.2,
	"Name":"ÜLKER ÇİZİ",
	"DeptId":3,"Status":0,
	"Adj":null
	},{
	"Id":3,
	"Quantity":1.35,
	"Price":11.95,
	"Name":"BEYAZ PEYNİR",
	"DeptId":3,
	"Status":1,
	"Adj":null
	},{
	"Id":5,
	"Quantity":1.0,
	"Price":8.95,
	"Name":"YOĞURT",
	"DeptId":3,
	"Status":0,
	"Adj":{"Type":1,"Amount":0.45,"percentage":5,"NoteLine1":"SÜT HAFTASI ÖZEL İNDİRİMİ"}
	},{
	"Id":2,
	"Quantity":2.5,
	"Price":4.49,
	"Name":"BULGUR",
	"DeptId":2,
	"Status":1,
	"Adj":null
	}],
"Adjustments":[{
	"Type":3,
	"Amount":-10.02,
	"percentage":15,
	"NoteLine1":"ÖZEL MÜŞTERİ İNDİRİMİ"
	}],
"Payments":[{
	"Type":0,
	"Index":0,
	"PaidTotal":20.0,
	"SequenceNo":0
	},{
	"Type":1,
	"Index":0,
	"PaidTotal":36.76,
	"SequenceNo":1
	}],
"FooterNotes":[
	"ÜRÜN İNDİRİMİ  :    *0,43",
	"ARATOP İNDİRİMİ:   *10,02",
	"TOPLAM İNDİRİM :   *10,45",
	"   **** İYİ GÜNLER ****",
	" www.hugin.com.tr",
	" 0212 212 2121",
	" MERSİS NO: 121244112344123124"
	],
"EndOfReceiptInfo":{"CloseReceiptFlag":false,"BarcodeFlag":false,"Barcode":null}
}

```

Return value:

    <ErrCode>|<Status>

#### 3.2.30. string PrintJSONDocumentDeptOnly (string jsonStr)

Prints Hugin Json sales document. (You can find Hugin Json Sale Document Object under at PrintJSONDocument title) 
ECR must be in selling state. It means PrintDocumentHeader called before.
The sample Json document placed under PrintJSONDocument title.

Note areas on JSONItem and Adjustment objects can be used for this function.
Notes can be placed after sale item and item adjustments.
Notes must be max 2 line:
    2 x 48 characters for FP300 Printers
    2 x 36 characters for FT202 Printers

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _jsonStr_ | json object | string |

Return value:

    <ErrCode>|<Status>

#### 3.2.31. string PrintSalesDocument (string jsonStr)

Prints Hugin Json sales document. (Differents with PrintJSONDocumentDeptOnly, this function send sales document info in one packege to printer, so its more faster ) 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _jsonStr_ | json object | string |

Return value:

    <ErrCode>|<Status>|<ZId>|<ReceiptId>|<Date>|<Time>|<DocumentType>|
    Payment info block repeats for each payment
    <PaymentType>|<Index>|<PaidTotal>|<PaymentNote>

#### 3.2.32. string PrintCurrentAccountCollectionDocumentHeader (string tcknVkn, string customerName, string docSerial, DateTime docDate, decimal amount)

Prints current acount collection document header 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _tcknVkn_ | customer TCKN or VKN | string(10|11)
| _customerName_ | customer name | string(30)
| _docSerial_ | document serial | string(30)
| _docDate_ | document date | DateTime
| _amount_ | document amount | Decimal(999.999,99)


Return value:

    <ErrCode>|<Status>|<DocumentNo>

<br>

#### 3.2.32.1. string PrintCurrentAccountCollectionDocumentHeader(string tcknVkn, string customerName, string docSerial, DateTime docDate, int amount)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.33. string PrintReceiptBarcode (int barcodeType, string barcode)

Prints barcode with choosen type to end of receipt. (For Vx675 model)

BARCODE TYPES:
1- EAN
2- QRN
3- C039
4- C128

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _barcodeType_ | barcode type as enum value | int(1-4)
| _barcode_ | barcode | string



Return value:

    <ErrCode>|<Status>

#### 3.2.34. string PrintEDocumentCopy(int docType, string[] lines)

Prints E-Archieve or E-Invoice document on FP300.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _docType_ | document type enum value: E-Invoice = 2, E-Archieve = 3 | int(2 or 3)
| _lines _ | lines to print | string array


Return value:

    <ErrCode>|<Status>
    
#### 3.2.35. string PrintSlip(int type, string[] lines)

Prints EFT payment content on FP300 ECR. This function used only when EFT-POS device managed by Sales Application, that means EFT-POS connected to PC directly.
Function allows to print Customer copy, Merchant copy and Error slips.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _type_ | Slip types: <br>1- Customer copy<br>2- Merchant copy<br> 3- Error Slips| int
| _lines_ | Slip contents. First character of line indicates font information of line.<br>1- Normal <br>2- Medium <br>3- Bold | string[]



Return value:

    <ErrCode>|<Status>
    

<br>_Errors_:

| [_Error Code_](#23error-codes)   | Title                          |
|-----------------------------------|--------------------------------|
|    3                              |    ERR_INVALID_STATE<br>_Call this function after payments are completed._         |
|    5                              |    ERR_INVALID_PRM             |
|    111                            |    ERR_LINE_LEN<br>_Invalid line length_           |

<br>

#### 3.2.2.36. string PrintInvoiceHeader(DateTime invoiceDT, string serial, string orderNo, Customer customerInfo)

Starts invoice from internal printer.

<br>

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _invoiceDT_ | invoice date time |DateTime
| _serial_ | invoice serial number |string(10)
| _orderNo_ | invoice order number| string(10)
| _customerInfo_ | customer info |Hugin.Common.Customer

<br>

Return value:

    <ErrCode>|<Status>|<DocumentNo>|<ZNo>|<VatRate>|<VatAmount>

<br>

#### 3.2.2.37.  string PrintReturnDocumentHeader(DateTime invoiceDT, string serial, string orderNo, Customer customerInfo)

Starts Return Document.

<br>

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _invoiceDT_ | invoice date time |DateTime
| _serial_ | document serial number |string(10)
| _orderNo_ | document order number| string(10)
| _customerInfo_ | customer info |Hugin.Common.Customer

<br>

Return value:

    <ErrCode>|<Status>|<DocumentNo>|<ZNo>|<VatRate>|<VatAmount>

<br>

#### 3.2.2.38. string PrintSelfEmployementHeader(Customer customer, Service[] services)

Starts Self Employment Invoice

<br>

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _customerInfo_ | customer info |Hugin.Common.Customer
| _services_ | list of services| Hugin.Common.Service[]
<br>

Return value:

    <ErrCode>|<Status>|<DocumentNo>|<ZNo>|<VatRate>|<VatAmount>
<br>

#### 3.2.2.39 string PrintSubtotal(decimal stoppageAmount)

Gets subtotals using  stoppage amount.

<br>


Parameters:

| _name_ | description | type
| --- | --- | --- |
| _stoppageAmount_ |stopaj amount|Decimal(999999,98)

<br>

Return value:

    <ErrCode>|<Status>|<DocumentNo>|<ZNo>|<VatRate>|<VatAmount>

<br>

#### 3.2.2.39.1. string PrintSubtotal(int stoppageAmount)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>

#### 3.2.2.40 string RefundEFTPayment(int acquierID)

<br>

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _acquierID_ |  It is the ID value that identifies the bank in credit card and debit card payments.r.


<br>

Return value:

    <ErrCode>|<Status>
    
<br>

Errors:

| Error Code  | Enum Value | Description|
|-----------------------------------|--------------------------------|----------------------|
|    3                              |    ERR_INVALID_STATE           | İnvalid state. Application state is not suitable
|    5                              |    ERR_INVALID_PRM             | Invalid parameter. Given parameter of function is invalid
|    177                            |    ERR_EFT_RETURN_FAIL         | Failed EFT return transaction

<br>

### 3.3.Reports
Sales application can trigger ECR for take report. Functions for report listed at this subject. Sales application may reveive report content without print lines. In such a case, some function takes _copy_ paramter, it means print report on paper or get only report content or either print and get content. 

_copy_ parameter takes these values,

| value | description                                |
|-------|--------------------------------------------|
| 1     | Get content only (not supported)           |               |
| 2     | Print paper only                           |
| 3     | Print paper and get content(not supported) |


Common Error codes in report functions are,


| [_Error Code_](#23error-codes)   | Title                   |
|-----------------------------------|-------------------------|
|    3                              |    ERR_INVALID_STATE    |
|    20                             |    ERR_FM_CLOSED        |
|    91                             |    ERR_CAHIER_AUTH      |
|    8                              |    ERR_NO_PAPER         |
|    32                             |    ERR_EJ_REMOVED       |
|    33                             |    ERR_EJ_MISMATCH      |
|    34                             |    ERR_EJ_OLD           |
|    35                             |    ERR_NEW_EJ           |
|    36                             |    ERR_EJ_ZREQUIRED     |
|    38                             |    ERR_EJ_FULL          |
|    5                              |    ERR_INVALID_PRM      |

#### 3.3.1. string PrintXReport (int copy)

Prints X report. X report includes all Z report contents but X report is not fiscal report. X report provides to see Z report contents without reset payments

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _copy_ | printer target copy option | Int(1-3) |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>



#### 3.3.2. string PrintXPluReport (int  firstPlu, int  lastPlu, int  copy)

Prints X report between given plu range. PLU range must be smaller than 1000 PLU.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _firstPlu_ | First PLU number | Int(1-200000)
| _lastPlu_ | Last PLU number | Int(1-200000)
| _copy_ | printer target copy option  | Int(1-3) |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

Errors:

| [_Error Code_](#23error-codes)   | Title                     |
|-----------------------------------|---------------------------|
|    59                             |    ERR_DAILY_PLU_LIMIT    |


#### 3.3.3. PrintSystemInfoReport (int copy)

Prints system info report.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _copy_ | printer target copy option  | Int(1-3) |

#### 3.3.4. PrintReceiptTotalReport (int copy)

Prints receipt summary report. This report includes totals of sales grouped by receipt.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _copy_ | printer target copy option  | Int(1-3) |

Errors:

| [_Error Code_](#23error-codes)   | Title                        |
|-----------------------------------|------------------------------|
|    97                             |    ERR_ECR_NONFISCAL         |

#### 3.3.5. string PrintZReport ()

Prints Z report. Z report is a typical end-of-day report containing all balances of sold items per category and the total amount that should be in the drawer. It resets day totals

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

Errors:

| [_Error Code_](#23error-codes)   | Title                    |
|-----------------------------------|--------------------------|
|    17                             |    ERR_FM_DAILY_LIMIT    |
|    18                             |    ERR_FM_FULL           |

#### 3.3.6. string PrintPeriodicDateReport (DateTime  firstDay, DateTime  lastDay, int  copy, bool  detail)

Prints periodic report. Report contains payment informations between two dates.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _firstDay_ | first day value | DateTime(Fiscalization date to Last receipt date) |
| _lastDay_ | last day value | DateTime(Fiscalization date to Last receipt date) |
| _copy_ | printer target | Int(1-3) |
| _detail_ | detailed or not | boolean(true means each receipt total will be printed in report)|

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

Errors:

| [_Error Code_](#23error-codes)   | Title                        |
|-----------------------------------|------------------------------|
|    77                             |    ERR_FMSEARCH_NO_RESULT    |
|    97                             |    ERR_ECR_NONFISCAL         |

#### 3.3.7. string PrintPeriodicZZReport (int  firstZ, int  lastZ, int  hardcopy, bool  detail)

Prints periodic report. Periodic report contains one or more Z report informations.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _firstZ_ | First Z id of range | Int(1-3650) |
| _lastZ_ | Last Z id of range | Int(1-3650) |
| _copy_ | printer target | Int(1-3) |
| _detail_ | detailed or not | boolean(true means each receipt total will be printed in report) |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

Errors:

| [_Error Code_](#23error-codes)   | Title                        |
|-----------------------------------|------------------------------|
|    77                             |    ERR_FMSEARCH_NO_RESULT    |
|    97                             |    ERR_ECR_NONFISCAL         |


#### 3.3.8. string PrintEJPeriodic (DateTime  day, int  copy)

Prints periodic reports daily. This report can take only fiscal mode.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _day_ | Reporting date | DateTime
| _copy_ | printer target | Int(1-3) |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

#### 3.3.9. string PrintEJPeriodic (DateTime  startTime, DateTime  endTime, int  copy)

Prints periodic reports between two dates. This report can take only fiscal mode. 

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _startTime_ | Starting date | DateTime(Fiscalization date to Last receipt date) |
| _endTime_ | End date | DateTime(Fiscalization date to Last receipt date) |
| _copy_ | printer target | Int(1-3) |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

#### 3.3.10. string PrintEJPeriodic (int  ZStartId, int  docStartId, int  ZEndId, int  docEndId, int  copy)

Prints periodic reports between two z numbers. This report can take only fiscal mode.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _ZStartId_ | First Z number where the reports starts | Int(1-3650)
| _docStartId_ | First document id where the report starts |  Int(9999)
| _ZEndId_ | Last Z number where the reports ends |  Int(1-3650)
| _docEndId_ | Last document id where the report ends | Int(9999)
| _copy_ | Printer target | Int(1-3) |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

#### 3.3.11. string PrintEJDetail (int copy)

Prints report that general information about the use of EJ.
EJ No, Frist Z no, Last Z no, First Receipt no, Last Receipt No, Total EJ Line, Used EJ Line

| _name_ | description | type
| --- | --- | --- |
| _copy_ | Printer target | Int(1-3)

Return value:

    <ErrCode>|<Status>|<EJNo>|<FirstZNo>|<FirstReceiptNo>|<LastZNo>|<LastReceiptNo>|<TotalEJLine>|<UsedEJLine>


#### 3.3.12. string PrintEndDayReport ()

Prints end day report on EFT-POS

Return value:

    <ErrCode>|<Status>

#### 3.3.13. string PrintZReport(int copy)

Z Prints the report. The Z report is some kind of end-of-day report. Includes the department and total amount information of the products sold. The day resets the total values.

<br>

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _copy_ | print option  |int values: <br>0 : Paper <br>1 : Main Unit<br>2 : Both

<br>


Return value:

    <ErrCode>|<Status>|<DocumentNo>|<ZNo>

_Errors_:

| Error Code   | Enum Values| Description
|-----------------------------------|--------------------------|----------------------|
|    17                             |    ERR_FM_DAILY_LIMIT    | Daily Z limit.This error occurs, if you exceed Z report count per a day. You have to wait next day to take Z report.
|    18                             |    ERR_FM_FULL           | FM is full ECR is blocked, Service intervention required.

<br>

#### 3.3.14.  string PrintZReport(int count, decimal amount, bool isAffectDrawer)


Parameters:

| _name_ | description | type
| --- | --- | --- |
| _count_ | print option | Int(1-3)
| _amount_ | miktar | decimal
| _isAffectDawer_ | print option | boolean(true/false)

Return value:

    <ErrCode>|<Status>|<EJNo>|<FirstZNo>|<FirstReceiptNo>|<LastZNo>|<LastReceiptNo>|<TotalEJLine>|<UsedEJLine>

<br>

#### 3.3.15.  string GetReportContent()

Used to retrieve the contents of the last printed report.

Return value:

     <ErrCode>|<Status>|<DocumentNo>|<ZNo>|<ReportContent>

<br>

#### 3.3.16. string PrintODocPeriodic(DateTime firstDate, DateTime lastDate, int oDocType)

Used to receive an EJcopy of other documents (invoice, return document and  self-employment invoice) between two dates.

<br>

Parameters:

| _name_ | description | type
| --- | --- | --- |
| firstDate| first date| DateTime
| lastDate| last date|  DateTime
| oDocType| Document Type |  Int(0-2)


Return value:

     <ErrCode>|<Status>|<DocumentNo>|<ZNo>
<br>

#### 3.3.17. string PrintODocPeriodic(int oDocType)

It is used to receive an EJcopy of other documents (invoice, return document, self-employment invoice).

<br>

Parameters:
| _name_ | description | type
| --- | --- | --- |
| oDocType| Document Type |  Int(0-2)


Return value:

     <ErrCode>|<Status>|<DocumentNo>|<ZNo>
<br>



### 3.4.Utility

#### 3.4.1. string CheckPrinterStatus ()

Gives information about  printer status. Sales application can learn ECR state or blocking error reason with this function. This function can only use getting status, cannot do any fiscal operation.

Return value:

    <ErrCode>|<Status>|<Date>|<Time>|NULL|NULL|NULL|NULL|NULL


#### 3.4.2. string SignInCashier (int  id, string  password)

Signs in cashier

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | cashier id to be sign in | Int(1-9)
| _password_ | cashier password have to be formed numeric characters | String(5)

Return value:

    <ErrCode>|<Status>|NULL|NULL|<CashierName>|NULL|NULL|NULL<AuthorizationLvl>
    

    
Default Cashier:

| id | password |authorized level | description
| --- | --- | --- | --- |
| 1,2,3,4,5 | 1234 | Sale | These cashiers can only sale.
| 6,7,8, | 1357 | Sale, Z report | These cashiers can Sale and take Z report
| 9 | 14710 | Sale, Z Report, Program | This cashier can change settings, Sale and  take Z report

Errors:

| [_Error Code_](#23error-codes)   | Title                  |
|-----------------------------------|------------------------|
|    91                             |    ERR_CASHIER_AUTH    |

#### 3.4.3. string CheckCashierIsValid (int  id, string  password)

To check cashier's password and gets unsuccessful login attempt. Unsuccessful login attempt count is five per a day. If cashier exceed this count, cashier is blocked for 24 hours.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _id_ | cashier id to be check | Int(1-9)
| _password_ | cashier password have to be formed numeric characters | String(5)

Return value:

    <ErrCode>|<Status>|NULL|NULL|<KasiyerID>|NULL|NULL| <IncorrectLoginCount>| <AuthorizationLvl>|


Errors:

| [_Error Code_](#23error-codes)   | Title                  |
|-----------------------------------|------------------------|
|    91                             |    ERR_CASHIER_AUTH    |

#### 3.4.4. string CashIn (decimal  amount)

Makes inflow cash to cash register

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _amount_ | value of cash amount | Decimal(999999,99)

Return value:

    <ErrCode>|<Status>|NULL|NULL|NULL|<Amount>|NULL|NULL|NULL|

Errors:

| [_Error Code_](#23error-codes)   | Title                       |
|-----------------------------------|-----------------------------|
|    96                             |    ERR_DAILY_TOTAL_LIMIT    |

<br>

#### 3.4.4.1. string CashIn(int amount)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>


#### 3.4.5. string CashOut (decimal  amount)

Makes outflow cash from cash register

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _amount_ | value of cash amount | Decimal(999999,99)

Return value:

    <ErrCode>|<Status>|NULL|NULL|NULL|<Amount>|NULL|NULL|NULL|

Errors:

| [_Error Code_](#23error-codes)   | Title                       |
|-----------------------------------|-----------------------------|
|    94                             |    ERR_NOT_ENOUGH_MONEY     |

<br>

#### 3.4.5.1. string CashOut(int amount)

It has the same properties as the previous method, the only difference is the parameter which has int value instead of the decimal.

<br>


#### 3.4.6. bool Connect (Object connObj, Hugin.Common.DeviceInfo serverInfo)

Start matching with ECR

Connected connection object must belong to;

    System.IO.Ports.SerialPort

or

    System.Net.Sockets.Socket classes.

DeviceInfo class is accessible on Hugin.Common DLL class library.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _connObj_ | connection object on your side |
| _serverInfo_ | server device info object |

Return value:

true if matching done successfully

#### 3.4.7. string GetDrawerInfo ()

Gets drawer info from ECR

Return value:

     <ErrCode>|<Status>|<TotalDocumentCount>|<TotalAmount>|<FiscalReceiptCount>| <FiscalReceiptTotalAmount>|<VoidedDocumentCount>|<VoidedAmount>|<DiscountTotalAmount>|<CashInId>|<CashInCount>|<CashInAmount>|<CashOutId>|<CashOutCount>|<CashOutAmount>|<PaymentType>|<Index>|<Amount>



Repeaitive Payments Block:
	
	<PaymentType>|<Index>|<Amount>


#### 3.4.8. string GetLastDocumentInfo (bool  lastZ)

Gets information about last printed document.

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _lastZ_ | Gets last Z Report Info otherwise last receipt info returns | boolean(true gets last Z report info)

Return value:

     <ErrCode>|<Status>|<DocumentId>|<ZNo>|<EJNo>|<DocumentType>| <DocumentDate>| <DocumentTime>

#### 3.4.9. string ClearError ()

Try to cancel printing report. Some reports support this function.

Return value:

    <ErrCode>|<Status>

#### 3.4.10. string OpenDrawer ()

Opens drawer. 

Return value:

    <ErrCode>|<Status>

#### 3.4.11. string StartNFReceipt ()

Starts non-fiscal receipt. Used for free text reports or documents.

Return value:

    <ErrCode>|<Status>

Errors:

| [_Error Code_](#23error-codes)   | Title                      |
|-----------------------------------|----------------------------|
|    95                             |    ERR_DAILY_RCPT_COUNT    |

#### 3.4.12. string WriteNFLine (string[]  lines)

Writes comment lines to non-fiscal receipt
<!-- todo: font opsiyonu eklenmeli -->

Parameters:

| _name_ | description | type
| --- | --- | --- |
| _lines_ | lines to write as string array | String Array (Line length is 48 for FP300, 32 for FT202 and Vx675 models)|

Return value:

    <ErrCode>|<Status>

#### 3.4.13. string CloseNFReceipt ()

Closes non-fiscal receipt

Return value:

    <ErrCode>|<Status>

#### 3.4.14. string GetLastLog ()

Gets last log info on ECR

Return value:

    <Command>|<SequenceNo>|<FPUState>|<ErrorCode>|<ErrorMessage>

#### 3.4.15. string GetECRVersion ()

Gets connected ECR version info.

Retrun value:

	<VersionInfo>


### 3.5.Properties

#### 3.5.1. ICompactPrinter Printer

Returns current static CompactPrinter instance. If printer instance is null, creates new instance.

#### 3.5.2. string FiscalRegisterNo

You have to set printer fiscal serial info before calling Connect method. Get and Set accesors already exists in this property.

#### 3.5.3. bool IsVx675

Returns true if external device model is Vx675.

#### 3.5.4. string LogDirectory

You can set or get library logging directory with this property. 

NOTE : In Java Library, this property equals to "SetDebugFolder(string path)"

#### 3.5.5. int LogerLevel

Provides you to set the log level. There are 6 log levels.

```csharp
	public enum LogLevel
    {
        FATAL = 1,
        ERROR = 2,
        WARN = 3,
        INFO = 4,
        DEBUG = 5,
        HIDE_BUG = 6
    }
```
NOTE: In Java Library, it equals to "SetDebugLevel(int level)"

#### 3.5.6. string LibraryVersion

Gets current library assembly version info.

#### 3.5.7. int PrinterBufferSize

Gets supported buffer size info by library  serial port or TCP/IP connection.
