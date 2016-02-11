##1. Introduction

1. Introduction

 This document has been prepared for ensure communication between Fiscal Printer and user side(PC) by CompactPrinter interface.

 CompactPrinter is a .NET  dynamic link library. Minimum requirement is .NET Framework 4 on Windows 7/8.

##2. Library Implementation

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

Hugin.Common.dll contains helper functions for other DLL's and project. Also it contains DeviceInfo class which is required for sending server infos to Compact Printer as a parameter on matching state. Hugin.GMPCommon.dll and Hugin.ExDevice.dll libraries are used for low level operations. Hugin.POS.CompactPrinter.dll uses these DLLs. So you do not need to reference them. Our main function are located in Hugin.POS.CompactPrinter.dll.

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
- Enter service mode
- Get current logo lines by given index number
- Change necessary item
- Set logo lines on correct index
- Exit service mode


**Example - Selling an item**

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
serverInfo.Brand = System.Environment.MachineName;
serverInfo.IP = System.Net.IPAddress.Parse(GetIPAddress());
serverInfo.IPProtocol = IPProtocol.IPV4;
serverInfo.Model = CreateMD5(GetMBId()).Substring(0, 8);// "FP300";
serverInfo.Port = Convert.ToInt32(txtTcpPort.Text);
serverInfo.TerminalNo = txtFiscalId.Text.PadLeft(8, '0');
serverInfo.Version = new FileInfo(System.Reflection.Assembly.GetExecutingAssembly().Location).LastWriteTime.ToShortDateString();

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
// Serial 
string serial = txtInvoiceNum.Text;

// Amount
decimal amount = nmrInvoiceTotal.Value;

// Date
DateTime date = dtInvoiceDate.Value;

response = new CPResponse(bridge.Printer.PrintDocumentHeader(serial, amount, date));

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

**Getting report content whiler printing report**

CompactPrinter send report lines to your application while printing a report at the same time. There is a event handler mechanism named "OnReportLineHandler"  for applying this.

```csharp
public delegate void OnReportLineHandler(object sender, OnReportLineEventArgs e);

public class OnReportLineEventArgs : EventArgs
{
string line;

public string Line
{
get { return line; }
}

public OnReportLineEventArgs(string line)
{
this.line = line;
}
}
```

On your application side firstly you have to bind this event to your target function.

```csharp
bridge.Printer.OnReportLine += new OnReportLineHandler(Printer_OnReportLine);
```

In your target function you can get report content line by line. If you want to set report content to applicaiton components, do not forget invoke is required. You can see one of example below.

```csharp
void Printer_OnReportLine(object sender, OnReportLineEventArgs e)
{
AddReportLine(e.Line); 
}

private delegate void AddReportLineDelegate(string line);
private void AddReportLine(string line)
{
if (txtResult.InvokeRequired)
{
txtResult.Invoke(new AddReportLineDelegate(AddReportLine), line);
}
else
{
txtResult.AppendText(line + Environment.NewLine);
txtResult.ScrollToCaret();
}
}
```


**Error Codes:**

| **Error Code** | **Enum** | **Definition** |
| --- | --- | --- |
| 1 | ERR\_DATA\_CORRUPT | Missing data (it should come up as length) |
| 2 | ERR\_CRC | Data changed |
| 3 | ERR\_INVALID\_STATE | Application state is not suitable |
| 4 | ERR\_INVALID\_CMD | Invalid command |
| 5 | ERR\_INVALID\_PRM | Invalid parameter |
| 6 | ERR\_OPERATION\_FAILED | Operation failed |
| 7 | ERR\_CLEAR\_REQUIRED | Clear required after error |
| 8 | ERR\_NO\_PAPER | No paper on printer |
| 9 | ERR\_MATCH\_ERROR | Could not match device |
| --- | --- | --- |
| 11 | ERR\_FM\_LOAD\_ERROR | Error occured when getting fiscal memory info |
| 12 | ERR\_FM\_REMOVED | Fiscal memory not connected |
| 13 | ERR\_FM\_MISMATCH | Fiscal Memory mismatch |
| 14 | ERR\_NEW\_FM | Fiscal memory needs to format |
| 15 | ERR\_FM\_INIT | Error occured when formatting FM |
| 16 | ERR\_FM\_FISCALIZE | FM could not fiscalize |
| 17 | ERR\_FM\_DAILY\_LIMIT | Daily  Z limit |
| 18 | ERR\_FM\_FULL | FM is full |
| 19 | ERR\_FM\_FORMATTED | FM formatted before |
| 20 | ERR\_FM\_CLOSED | FM closed |
| 21 | ERR\_FM\_INVALID | Invalid FM |
| 22 | ERR\_FM\_SAM\_CARD | Certificate could not getting SAM card |
| --- | --- | --- |
| 31 | ERR\_EJ\_LOAD | Error occured when getting EJ info |
| 32 | ERR\_EJ\_REMOVED | EJ removed |
| 33 | ERR\_EJ\_MISMATCH | EJ mismatch |
| 34 | ERR\_EJ\_OLD | Old EJ (Only EJ reportsı) |
| 35 | ERR\_NEW\_EJ | New EJ, waiting for approval |
| 36 | ERR\_EJ\_ZREQUIRED | EJ could not change, Z report required |
| 37 | ERR\_EJ\_INIT | EJ could not initialize |
| 38 | ERR\_EJ\_FULL | EJ is full |
| 39 | ERR\_EJ\_FORMATTED | EJ formatted before |
| --- | --- | --- |
| 51 | ERR\_RCPT\_TOTAL\_LIMIT | Receipt limit has been exceeded |
| 52 | ERR\_RCPT\_SALE\_COUNT | Sale count has been exceeded on receipt |
| 53 | ERR\_INVALID\_SALE | Invalid sale |
| 54 | ERR\_INVALID\_VOID | Invalid void operation |
| 55 | ERR\_INVALID\_CORR | Invalid correction operation |
| 56 | ERR\_INVALID\_ADJ | Invalid discount or fee |
| 57 | ERR\_INVALID\_PAYMENT | Invalid payment |
| 58 | ERR\_PAYMENT\_LIMIT | Payment limit has been exceeded |
| 59 | ERR\_DAILY\_PLU\_LIMIT | Exceed daily sale |
| --- | --- | --- |
| 71 | ERR\_VAT\_NOT\_DEFINED | VAT rate not defined before |
| 72 | ERR\_SECTION\_NOT\_DEFINED | Section not defined before |
| 73 | ERR\_PLU\_NOT\_DEFINED | PLU not defined before |
| 74 | ERR\_CREDIT\_NOT\_DEFINED | Invalid or missing credit payment info |
| 75 | ERR\_CURRENCY\_NOT\_DEFINED | Invalid or missing currency payment info |
| 76 | ERR\_EJSEARCH\_NO\_RESULT | No records were found on EJ |
| 77 | ERR\_FMSEARCH\_NO\_RESULT | No records were found on FM |
| 78 | ERR\_SUBCAT\_NOT\_DEFINED | Invalid sub-category |
| 79 | ERR\_FILESEARCH\_NO\_RESULT | No result were found on file search |
| --- | --- | --- |
| 91 | ERR\_CASHIER\_AUTH | Insufficient cashier  authority |
| 92 | ERR\_HAS\_SALE | FPU has sale (ex: Vat rate cannot change) |
| 93 | ERR\_HAS\_RECEIPT | FPU has receipt, Z required |
| 94 | ERR\_NOT\_ENOUGH\_MONEY | Not enough cash on drawer |
| 95 | ERR\_DAILY\_RCPT\_COUNT | Daily receipt limit has been exceeded |
| 96 | ERR\_DAILY\_TOTAL\_LIMIT | Daily TOTAL limit has been exceeded |
| 97 | ERR\_ECR\_NONFISCAL | ECR is not fiscal |
| --- | --- | --- |
| 111 | ERR\_LINE\_LEN | Line length too long |
| 112 | ERR\_INVALID\_VATRATE | Invalid VAT rate |
| 113 | ERR\_INVALID\_DEPTNO | Invalid depertmant number |
| 114 | ERR\_INVALID\_PLUNO | Invalid PLU number |
| 115 | ERR\_INVALID\_NAME | Invalid definiton(product name, PLU name, section name,....) |
| 116 | ERR\_INVALID\_BARCODE | Invalid barcode |
| 117 | ERR\_INVALID\_OPTION | Invalid option |
| 118 | ERR\_TOTAL\_MISMATCH | TOTAL value mismatch |
| 119 | ERR\_INVALID\_QUANTITY | Invalid quantity |
| 120 | ERR\_INVALID\_AMOUNT | Invalid amount |
| 121 | ERR\_INVALID\_FISCAL\_ID | Invalid fiscal number |
| --- | --- | --- |
| 131 | ERR\_BLK\_COVER\_OPEN | Cover opened |
| 132 | ERR\_BLK\_FM\_MESH | FM mesh has damaged |
| 133 | ERR\_BLK\_HUB\_MESH | HUB mesh has damaged |
| 134 | ERR\_BLK\_Z\_REQUIRED | Z report required(After 24 hours) |
| 135 | ERR\_BLK\_EJ\_INVALID | Invalid EJ |
| 136 | ERR\_BLK\_NOT\_LOAD\_CERTIFICATE | Certificates could not load |
| 137 | ERR\_BLK\_DT | Set date and time |
| 138 | ERR\_BLK\_DAILY\_FISCAL | Incompatible daily and FM |
| 139 | ERR\_BLK\_DB | Database error |
| 140 | ERR\_BLK\_LOG | Log error |
| 141 | ERR\_BLK\_SRAM | SRAM error |
| 142 | ERR\_BLK\_CERT\_MISMATCH | Incompatible certificate |
| 143 | ERR\_BLK\_VERSION | Version error |
| 144 | ERR\_BLK\_DAILY\_LOG\_OVER | Daily log limit has been exceeded |
| 145 | ERR\_BLK\_RESTART\_ECR | Re-start ECR |
| 146 | ERR\_BLK\_LOCK\_SIGN\_IN | Daily incorrect password has been exceeded by cashier or service |
| 147 | ERR\_BLK\_FISCALIEZED | ECR fiscalized, re-start now  |
| 148 | ERR\_BLK\_RETRY\_TO\_CONNECT\_RAD | Could not connect to GIB server, try again |
| 149 | ERR\_BLK\_LOADED\_CERTIFICATE | Certificates are loaded, re-start now |
| 150 | ERR\_BLK\_HSM\_FORMAT | HSM format error |
| 151 | ERR_BLK_REQUIRED_JUMPER_CLEAR | Service intervention  required|
| 170 | ERR_EFT_NOT_CONNECT | No EFT connection|
| 171 | ERR_EFT_INVALID_STATE | EFT-POS state is invalid|
| 172 | ERR_EFT_INCORRECT_CARD | Invalid Credit Card |
| 173 | ERR_EFT_DIFFERENT_AMOUNT | Different amount is not supported |
| 174 | ERR_EFT_NO_PROVISION | No provision |
| 175 | ERR_EFT_UNSUPPORTED_INSTALLMENT | Unsupported installment |
| 176 | ERR_EFT_VOID_FAIL | Payment void error |


Note: If error code is 0, operation is successful

**Status Codes:**

| **Status Code** | **Enum** | **Definition** |
| --- | --- | --- |
| 1 | ST\_IDLE | ECR has no sale |
| 2 | ST\_SELLING | On selling (Ex: cannot get report) |
| 3 | ST\_SUBTOTAL |  Subtotal calculated. |
| 4 | ST\_PAYMENT | Waiting for payment (ex: cannot sell) |
| 5 | ST\_OPEN\_SALE | Receipt have to close. Payment is done. |
| 6 | ST\_INFO\_RCPT | On receiving info receipt |
| 7 | ST\_CUSTOM\_RCPT | On custom receipt mdoe |
| 8 | ST\_IN\_SERVICE | In service menu |
| 9 | ST\_SRV\_REQUIRED | Service required |
| 10 | ST\_LOGIN | Cashier login has not been done. |
| 11 | ST\_NONFISCAL | ECR is not fiscal (Ex. EJ reports cannot get) |
| 12 | ST\_ON\_PWR\_RCOVR | there is a document which waiting for void |
| 13 | ST\_INVOICE | On invoice |
| 14 | ST\_CONFIRM\_REQUIRED | ECR waiting for confirm |


##3. Function Descriptions

###3.1.Programming  
#####3.1.1. string SetDepartment (int id, string name, int vatId, decimal price, int weighable)  

Sets department  
 
Parameters:  

| _name_ | description |
| --- | --- |
| _id_ | department id number |
| _name_ | department name |
| _vatId_ | department vat id |
| _price_ | price |
| _weighable_ | weighable or not |

Return value:

    <ErrCode>|<Status>|<Name>|<VatId>|<Price>|<Weighable>

####3.1.2. string GetDepartment (int  deptId)

Gets department info in given id  

Parameters:  

| _name_ | description |
| --- | --- |
| _deptId_ | Department id to be receive from ECR |

Return value:

    <ErrCode>|<Status>|<Name>|<VatId>|<Price>|<Weighable>

####3.1.3. string SetCreditInfo (int id, string name)

Sets credit info

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | credit id number |
| _name_ | credit name |

Return value:

    <ErrCode>|<Status>

####3.1.4. string GetCreditInfo(int id)

 Gets credit info in given id

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | credit id number |


Return value:

    <ErrCode>|<Status>|<CreditName>

####3.1.5. string SetCurrencyInfo (int id, string name, decimal exchangeRate)

Sets currency info

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | foreign currency id number |
| _name_ | foreign currency name |
| _exchangeRate_ | exchange rate |

Return value:

    <ErrCode>|<Status>|<CurrencyName>|<CurrencyExcRate>

####3.1.6. string GetCurrencyInfo(int id)

 Gets currency info in given id

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | foreign currency id number |

Return value:

    <ErrCode>|<Status>|<CurrencyName>|<CurrencyExcRate>



####3.1.7. string SetMainCategory (int id, string name)

Sets main category

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | category id |
| _name_ | category name |

Return value:

    <ErrCode>|<Status>|<MainCategoryName>

####3.1.8. string GetMainCategory (int  mainCatId)

Gets main category info in given id

Parameters:

| _name_ | description |
| --- | --- |
| _mainCatId_ | Main category id number |

Return value:

    <ErrCode>|<Status>|<MainCatId>|<MainCategoryName>

####3.1.9. string SetSubCategory (int id, string name, int mainCatId)

Sets sub category

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | category id |
| _name_ | category name |
| _mainCatId_ | main category id |

Return value:

    <ErrCode>|<Status>|<SubCatName>|<MainCatId>

####3.1.10. string GetSubCategory (int  subCatId)

Gets sub category info in given id as json format

Parameters:

| _name_ | description |
| --- | --- |
| _subCatId_ | Sub-Category id number |

Return value:

    <ErrCode>|<Status>|<Id>|<Name>|<MainCategoryId>

####3.1.11. string SaveCashier (int cashierId, string cashierName, string cashierPass)

Saves cashier

Parameters:

| _name_ | description |
| --- | --- |
| _cashierId_ | cashier id number |
| _cashierName_ | cashier name |
| _cashierPass_ | cashier password |

Return value:

    <ErrCode>|<Status>|<CashierName>

####3.1.12. string GetCashier (int  cashierId)

Gets cashierinfo in given id

Parameters:

| _name_ | description |
| --- | --- |
| _cashierId_ | cashier id number to get |

Return value:

    <ErrCode>|<Status>|<CashierName>

####3.1.13. string SignInCashier (int  id, string  password)

Signs in cashier

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | cashier id to be sign in |
| _password_ | cashier password have to be formed numeric characters and maximum length must be 5 |

Return value:

    <ErrCode>|<Status>|NULL|NULL|<CashierName>|NULL|NULL|NULL|<AuthorizationLvl>

####3.1.14. string CheckCashierIsValid (int  id, string  password)

Checks cashier is valid or not

Parameters:

| _name_ | description |
| --- | --- |
| _id_ | cashier id to be check |
| _password_ | cashier password to be check |

Return value:

    <ErrCode>|<Status>|NULL|NULL|<CashierName>|NULL|NULL|<IncorrectLoginCount>| <AuthorizationLvl>

####3.1.15. string GetLogo (int index)

Gets logo on FPU

Parameters:

| _name_ | description |
| --- | --- |
| _index | logo index |

Return value:

    <ErrCode>|<Status>|<LogoLine>

####3.1.16. System.DateTime GetDateTime ()

Gets printer date time to set date-time, printer must be in service mode

Return value:

printer date-time

####3.1.17. string GetVATRate (int index)

Gets VAT rates

Return value:

    <ErrCode>|<Status>|<VATRate>

####3.1.18. string SaveProduct (int pluNo, string productName, int deptId, decimal price, int weighable, string barcode, int subCatId)

Saves product in ECR

Parameters:

| _name_ | description |
| --- | --- |
| _pluNo_ | product id number |
| _productName_ | product name |
| _deptId_ | department id number |
| _price_ | product price |
| _weighable_ | weighable or not (1 or 0) |
| _barcode_ | product barcode |
| _subCatId_ | sub-category id number |

Return value:

    <ErrCode>|<Status>

####3.1.19.string GetProduct(int pluNo)

Gets product in given plu number

Parameters:

| _name_ | description |
| --- | --- |
| _pluNo_ | product PLU number, id |

Return value:

    <ErrCode>|<Status>|<DepartmentName>|<DepartmentId>|<Price>|<Weighable>|

<Barcode>|<SubCategoryId>

####3.1.20.string SaveGMPConnectionInfo (string  ip, int  port)

Sets ip and port info to connect to GMP

Parameters:

| _name_ | description |
| --- | --- |
| _ip_ | ip value to GMP connection |
| _port_ | port value to GMP connection |

Return value:

    <ErrCode>|<Status>

####3.1.21.string LoadGraphicLogo (System.Drawing.Image imageObject)

Loads graphical logo

Parameters:

| _name_ | description |
| --- | --- |
| _imageObject_ | image object to load |

Return value:

    <ErrCode>|<Status>

####3.1.22.string GetProgramOptions (int  progName)

Gets program option value

Parameters:

| _name_ | description |
| --- | --- |
| _progName_ | enum number having the following meanings:0 : Cutter1: Pay with EFT2 : Receipt Limit3 : Graphic Logo4 : Receipt Barcode |

Return value:

    <ErrCode>|<Status>|<ProgramOptionValue>

####3.1.23.string SaveProgramOptions (int  progName, string  progValue)

Saves program option value

Parameters:

| _name_ | description |
| --- | --- |
| _progName_ | enum number having the following meanings:0 : Cutter1: Pay with EFT2 : Receipt Limit3 : Graphic Logo4 : Receipt Barcode |
| _progValue_ | program value |

Return value:

    <ErrCode>|<Status>|<ProgramOptionValue>

###3. 2.Sale

####3.2.1. string PrintReceiptHeader()

Starts fiscal receipt.

Return value:

    <ErrCode>|<Status>|<ReceiptNo>

####3.2.2. string PrintDocumentHeader (string tckn_vkn, decimal amount, int docType)

Starts info receipt.

DocType:
         1 : Fatura
         2 : E-Fatura
         3 : E-Arşiv
         4 : Yemek Fişi
         5 : Otopark
         6 : Avans

NOTE: TCKN no must be 11 digits, VKN no must be 10 digits

Parameters:

| _name_ | description |
| --- | --- |
| _tckn_vkn_ | Customer TCKN or VKN no |
| _amount_ | Info receipt amount |
| _docType_ | document type ID|

Return value:

    <ErrCode>|<Status>|<DocumentNo> 
 

####3.2.3. string PrintItem (int PLUNo, decimal quantity, decimal amount, string name, int deptId, int weighable)

Prints sale item

NOTE: "deptId", "amount", "name", "weighable" parameters are not neccessary while selling a PLU item(if item has already saved before). Send "-1" value instead of them(name->null). So compact printer does not send a value as deparment id.
 You can save an item while selling with this function at same time on programability mode. You can send their own value on parameters;

"name" -> string
"deptId" -> int
"amount" -> decimal
"weighable" -> if weigable 1 or not 0


Parameters:

| _name_ | description |
| --- | --- |
| _PLUno_ | The PLU number of  item |
| _quantity_ |  Item's quantity |
| _amount_ | The amount of  item |
| _name_ | The name of  item |
| _deptId_ | The department id of  item  |
| _weighable_ | Item is weighable or not |

Return value:

    <ErrCode>|<Status>|<SubTotal>

####3.2.4. string PrintAdjustment (int adjustmentType, decimal amount, int percentage)

Prints adjustment

Parameters:

| _name_ | description |
| --- | --- |
| adjustmentType | enum number having the following meaning:0 : Fee1 : Percent Fee2 : Discount3: Percent Discount |
| amount | amount of adjustment |
| percentage | percentage value if adjustment type is 1 or 3 |

Return value:

    <ErrCode>|<Status>|<SubTotal>

####3.2.5. string Correction ()

Corrects last operation on document(sale, adjustment)

Parameters:Return value:

    <ErrCode>|<Status>|<SubTotal>
    
####3.2.6. string VoidItem(int PLUNo, decimal quantity)

Voids a sold item on document

Parameters:
| _name_ | description |
| --- | --- |
| PLUNo | PLU number of fiscal item |
| quantity | quantity of fiscal item |

Return value:

    <ErrCode>|<Status>|<SubTotal>

####3.2.7. string PrintSubtotal ()

Prints subtotal

Return value:

    <ErrCode>|<Status>|<SubTotal>|<PaymentAmount>

####3.2.8. string PrintPayment (int paymentType, int index, decimal paidTotal)

Prints payment info. If FPU has EFT-POS connection, EFT payment can be triggered by paymentType=1, index=1
<!-- todo: Minimal de olsa ilk versiyondan EFT-POS akışına destek verelim. GMP3’u inceleyip gerekenleri eklemek lazım -->

Parameters:

| _name_ | description |
| --- | --- |
| _paymentType_ | enum number having the following meanings:0 : Cash1 : Credit 2 : Check3 : Foreign Currency |
| _index_ | payment index |
| _paidTotal_ | payment amount |

Return value:

    <ErrCode>|<Status>|<SubTotal>|<PaidTotal>

####3.2.9. string CloseReceipt (bool slipCopy)

Closes receipt

Parameters:

| _name_ | description |
| --- | --- |
| _slipCopy_ | prints slip copy |

Return value:

    <ErrCode>|<Status>|<ReceiptNumber>

####3.2.10. string VoidReceipt ()

Voids receipt

Return value:

    <ErrCode>|<Status>|<ReceiptNumber>

####3.2.11. string PrintReceiptBarcode(string barcode)

Prints barcode

Parameters:

| _name_ | description |
| --- | --- |
| _barcode_ | barcode to print |

Return value:

    <ErrCode>|<Status>

####3.2.12. string PrintRemarkLine (string  line)

Prints remark line

Parameters:

| _name_ | description |
| --- | --- |
| _line_ | line to print |

Return value:

    <ErrCode>|<Status>

####3.2.13. PrintJSONDocument(string jsonStr)

Prints JSON Object string as a sale document

HUGIN JSON Sale Document Object:

```csharp
class Adjustment
    {
        public AdjustmentType Type = AdjustmentType.Discount;
        public decimal Amount = 0m;
        public int percentage = 0;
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
        public int DeptId;
        public int Status;
        public Adjustment Adj = null;
    }
    class JSONDocument
    {
        public List<JSONItem> FiscalItems = new List<JSONItem>();
        public List<Adjustment> Adjustments = new List<Adjustment>();
        public List<PaymentInfo> Payments = new List<PaymentInfo>();
        public List<String> FooterNotes = new List<string>();
    }
```

Parameters:

| _name_ | description |
| --- | --- |
| _jsonStr_ | json object string |

Return value:

    <ErrCode>|<Status>

###3.3.Reports
####3.3.1. string PrintXReport(int copy)

Prints X report. X report includes all Z report contents but X report is not fiscal report. X report provides to see Z report contents without reset payments

Parameters:

| _name_ | description |
| --- | --- |
| _copy_ | printer target copy count |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.2. string PrintXPluReport (int  firstPlu, int  lastPlu, int  copy)

Prints X report between given plu range

Parameters:

| _name_ | description |
| --- | --- |
| _firstPlu_ | First PLU number |
| _lastPlu_ | Last PLU number |
| _copy_ | printer target copy count |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.3. string PrintZReport (int copy)

Prints Z report. Z report is a typical end-of-day report containing all balances of sold items per category and the total amount that should be in the drawer. It resets day totals

Parameters:

| _name_ | description |
| --- | --- |
| _copy_ | printer target copy count |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.4. string PrintPeriodicDateReport (DateTime  firstDay, DateTime  lastDay, int  copy, bool  detail)

Prints periodic report. Report contains payment informations between two dates.

Parameters:

| _name_ | description |
| --- | --- |
| _firstDay_ | first day value |
| _lastDay_ | last day value |
| _copy_ | printer target |
| _detail_ | detailed or not |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.5. string PrintPeriodicZZReport (int  firstZ, int  lastZ, int  hardcopy, bool  detail)

Prints periodic report. Periodic report contains one or more Z report informations.

Parameters:

| _name_ | description |
| --- | --- |
| _firstZ_ | First Z id of range |
| _lastZ_ | Last Z id of range |
| _copy_ | printer target |
| _detail_ | detailed or not |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.6. string PrintEJPeriodic (DateTime  day, int  copy)

Prints periodic reports daily

Parameters:

| _name_ | description |
| --- | --- |
| _day_ | Reporting date |
| _copy_ | printer target |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.7. string PrintEJPeriodic (DateTime  startTime, DateTime  endTime, int  copy)

Prints periodic reports between two dates

Parameters:

| _name_ | description |
| --- | --- |
| _startTime_ | Starting date |
| _endTime_ | End date |
| _copy_ | printer target |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

####3.3.8. string PrintEJPeriodic (int  ZStartId, int  docStartId, int  ZEndId, int  docEndId, int  copy)

Prints periodic reports between two z numbers

Parameters:

| _name_ | description |
| --- | --- |
| _ZStartId_ | First Z number where the reports starts |
| _docStartId_ | First document id where the report starts |
| _ZEndId_ | Last Z number where the reports ends |
| _docEndId_ | Last document id where the report ends |
| _copy_ | Printer target |

Return value:

    <ErrCode>|<Status>|<DocNo>|<ZNo>

###3.4.Utility

####3.4.1. string CheckPrinterStatus ()

Checks printer status

Return value:

    <ErrCode>|<Status>|<Date>|<Time>

####3.4.2. string CashIn (decimal  amount)

Makes inflow cash to cash register

Parameters:

| _name_ | description |
| --- | --- |
| _amount_ | value of cash amount |

Return value:

    <ErrCode>|<Status>|NULL|NULL|NULL|<Amount>|NULL|NULL|NULL

####3.4.3. string CashOut (decimal  amount)

Makes outflow cash from cash register

Parameters:

| _name_ | description |
| --- | --- |
| _amount_ | value of cash amount |

Return value:

    <ErrCode>|<Status>|NULL|NULL|NULL|<Amount>|NULL|NULL|NULL

####3.4.4. bool Connect (Object connObj, Hugin.Common.DeviceInfo serverInfo)

Start matching with ECR

Connected connection object must belong to;

    System.IO.Ports.SerialPort

or

    System.Net.Sockets.Socket classes.

DeviceInfo class is accessible on Hugin.Common DLL class library.

Parameters:

| _name_ | description |
| --- | --- |
| _connObj_ | connection object on your side |
| _serverInfo_ | server device info object |

Return value:

true if matching done successfully

####3.4.5. string GetDrawerInfo ()

Gets drawer info from ECR

Return value:

     <ErrCode>|<Status>|<TotalDocumentCount>|<TotalAmount>|<FiscalReceiptCount>| <FiscalReceiptTotalAmount>|<VoidedDocumentCount>|<VoidedAmount>|

 <DiscountTotalAmount>

####3.4.6. string GetLastDocumentInfo (bool  lastZ)

Gets information about last printed document.

Parameters:

| _name_ | description |
| --- | --- |
| _lastZ_ | Gets last Z Report Info otherwise last receipt info returns |

Return value:

     <ErrCode>|<Status>|<DocumentId>|<ZNo>|<EJNo>|<DocumentType>| <DocumentDate>| <DocumentTime>

####3.4.7. string InterruptReport ()

Try to cancel printing report. Some reports support this function.

Return value:

    <ErrCode>|<Status>

####3.4.8. string OpenDrawer ()

Opens drawer

Return value:

    <ErrCode>|<Status>

####3.4.9. string StartNFReceipt ()

Starts non-fiscal receipt

Return value:

    <ErrCode>|<Status>

####3.4.10. string WriteNFLine (string[]  lines)

Writes comment lines to non-fiscal receipt
<!-- todo: font opsiyonu eklenmeli -->

Parameters:

| _name_ | description |
| --- | --- |
| _lines_ | lines to write as string array |

Return value:

    <ErrCode>|<Status>

####3.4.11. string CloseNFReceipt ()

Closes non-fiscal receipt

Return value:

    <ErrCode>|<Status>