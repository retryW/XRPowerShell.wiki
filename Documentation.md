
Below you will find a full list of implemented methods/functions, including their purpose and any default values.

**XRPowerShell** is made of a single PowerShell module (.psm1 file) containing multiple functions, as well as a few global variables, such as the webSocket id.

***

## Function list

### Connection functions
* [Connect-XRPL](#connect-xrpl)
* [Disconnect-XRPL](#disconnect-xrpl)

### Server functions
* [Get-ServerInfo](#get-serverinfo)
* [Get-ServerState](#get-serverstate)
* [Get-Fee](#get-fee)
* [Ping-Server](#ping-server)

### Account functions
* [Get-AccountChannels](#get-accountchannels)
* [Get-AccountCurrencies](#get-accountcurrencies)
* [Get-AccountInfo](#get-accountinfo)
* [Get-AccountLines](#get-accountlines)
* [Get-AccountObjects](#get-accountobjects)
* [Get-AccountOffers](#get-accountoffers)
* [Get-AccountTx](#get-accounttx)
* [Get-GatewayBalances](#get-gatewaybalances)
* [Get-NoRippleCheck](#get-noripplecheck)

### Ledger functions
* [Get-Ledger](#get-ledger)
* [Get-LedgerCurrent](#get-ledgercurrent)
* [Get-LedgerClosed](#get-ledgerclosed)
* [Get-LedgerData](#get-ledgerdata)
* Get-LedgerEntry (Not yet implemented)

### Transaction functions
* [Submit-Transaction](#submit-transaction)
* [Submit-MultiSigned](#submit-multisigned)
* [Get-Transaction](#get-transaction)

### Utility functions
* [Send-CustomTx](#send-customtx)


***

## Functions

### Connect-XRPL
> The Connect-XRPL function creates a websocket connection to a public rippled server.

* [_string_] **SocketURL** | The secure websocket address used to as the destination for the websocket connection. Note: this is a positional parameter and can be entered directly after the function call.

```powershell
Connect-XRPL "wss://s1.ripple.com:443"
```

***

### Disconnect-XRPL
> The Disconnect-XRPL function closes the active websocket connection to a public rippled server.

```powershell
Disconnect-XRPL
```

***

### Get-ServerInfo

> The Get-ServerInfo command asks the server for a human-readable version of various information about the rippled server being queried.

* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-ServerInfo -ToString
```

***

### Get-ServerState

> The Get-ServerState command asks the server for various machine-readable information about the rippled server's current state. The response is almost the same as the server_info method, but uses units that are easier to process instead of easier to read. (For example, XRP values are given in integer drops instead of scientific notation or decimal values, and time is given in milliseconds instead of seconds.)

* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-ServerState -ToString
```

***

### Get-Fee

> The Get-Fee command reports the current state of the open-ledger requirements for the transaction cost. This requires the FeeEscalation amendment to be enabled.

* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-Fee
```

***

### Ping-Server

> The Ping-Server command returns an acknowledgement, so that clients can test the connection status and latency.

* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Ping-Server
```

***

### Get-AccountChannels

> The Get-AccountChannels method returns information about an account's Payment Channels. This includes only channels where the specified account is the channel's source, not the destination. (A channel's "source" and "owner" are the same.) All information retrieved is relative to a particular version of the ledger.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Destination** | (optional) The unique identifier of an account, typically the account's Address. If provided, filter results to payment channels whose destination is this account.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_Int32_] **Limit** | (optional) Limit the number of transactions to retrieve. The server is not required to honor this value. Must be within the inclusive range 10 to 400. Defaults to 10.
* [_string_] **Marker** | (optional) Value from a previous paginated response. Resume retrieving data where that response left off.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountChannels "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -Limit 20 -ToString
```

***

### Get-AccountCurrencies

> The Get-AccountCurrencies command retrieves a list of currencies that an account can send or receive, based on its trust lines. (This is not a thoroughly confirmed list, but it can be used to populate user interfaces.)

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_switch_] **Strict** | (optional) If true, only accept an address or public key for the account parameter. Defaults to false.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountCurrencies "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -Strict
```

***

### Get-AccountInfo

> The Get-AccountCurrencies command retrieves a list of currencies that an account can send or receive, based on its trust lines. (This is not a thoroughly confirmed list, but it can be used to populate user interfaces.)

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_switch_] **Queue** | (optional) If true, and the FeeEscalation amendment is enabled, also returns stats about queued transactions associated with this account. Can only be used when querying for the data from the current open ledger.
* [_switch_] **SignerLists** | (optional) If true, and the MultiSign amendment is enabled, also returns any SignerList objects associated with this account.
* [_switch_] **Strict** | (optional) If true, only accept an address or public key for the account parameter. Defaults to false.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountInfo "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE"
```

***

### Get-AccountLines

> The Get-AccountLines method returns information about an account's trust lines, including balances in all non-XRP currencies and assets. All information retrieved is relative to a particular version of the ledger.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_string_] **Peer** | (optional) The Address of a second account. If provided, show only lines of trust connecting the two accounts.
* [_Int32_] **Limit** | (optional) Limit the number of transactions to retrieve. The server is not required to honor this value. Must be within the inclusive range 10 to 400. Defaults to 10.
* [_string_] **Marker** | (optional) Value from a previous paginated response. Resume retrieving data where that response left off.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountLines "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -Peer "rK6g2UYc4GpQH8DYdPG7wywyQbxkJpQTTN" -Limit 15
```

***

### Get-AccountObjects

> The Get-AccountObjects command returns the raw ledger format for all objects owned by an account. For a higher-level view of an account's trust lines and balances, see the [Get-AccountLines](#get-accountlines) method instead.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_AccountObjectTypes_] **Type** | (optional) If included, filter results to include only this type of ledger object. The valid types are: Check, DepositPreath, Escrow, Offer, PaymentChannel, SignerList, and State (trust line).
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_string_] **Peer** | (optional) The Address of a second account. If provided, show only lines of trust connecting the two accounts.
* [_Int32_] **Limit** | (optional) Limit the number of transactions to retrieve. The server is not required to honor this value. Must be within the inclusive range 10 to 400. Defaults to 10.
* [_string_] **Marker** | (optional) Value from a previous paginated response. Resume retrieving data where that response left off.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountObjects "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -Type Escrow
```

***

### Get-AccountOffers

> The Get-AccountOffers method retrieves a list of offers made by a given account that are outstanding as of a particular ledger version.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_Int32_] **Limit** | (optional) Limit the number of transactions to retrieve. The server is not required to honor this value. Must be within the inclusive range 10 to 400. Defaults to 10.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountOffers "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -Limit 15
```

***

### Get-AccountTx

> The Get-AccountTx method retrieves a list of transactions that involved the specified account.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_Int32_] **Limit** | (optional) Limit the number of transactions to retrieve. The server is not required to honor this value. Must be within the inclusive range 10 to 400. Defaults to 10.
* [_string_] **Marker** | (optional) Value from a previous paginated response. Resume retrieving data where that response left off.
* [_Int32_] **LedgerMax** | (optional) Use to specify the most recent ledger to include transactions from. A value of -1 instructs the server to use the most recent validated ledger version available.
* [_Int32_] **LedgerMin** | (optional) Use to specify the earliest ledger to include transactions from. A value of -1 instructs the server to use the earliest validated ledger version available.
* [_switch_] **Binary** | (optional) Defaults to false. If set to true, returns transactions as hex strings instead of JSON.
* [_switch_] **Forward** | (optional) Defaults to false. If set to true, returns values indexed with the oldest ledger first. Otherwise, the results are indexed with the newest ledger first. (Each page of results may not be internally ordered, but the pages are overall ordered.)
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-AccountTx "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -LedgerMin 47227450 -LedgerMax 47469994
```

***

### Get-GatewayBalances

> The Get-GatewayBalances command calculates the total balances issued by a given account, optionally excluding amounts held by operational addresses.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_string_] / [_array_] **HotWallet** | (optional) An operational address to exclude from the balances issued, or an array of such addresses.
* [_switch_] **Strict** | (optional) If true, only accept an address or public key for the account parameter. Defaults to false.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-GatewayBalances "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -LedgerIndex "validated" -HotWallet "rK6g2UYc4GpQH8DYdPG7wywyQbxkJpQTTN"
```

***

### Get-NoRippleCheck

> The Get-NoRippleCheck command provides a quick way to check the status of the DefaultRipple field for an account and the NoRipple flag of its trust lines, compared with the recommended settings.

* [_string_] **Address** | The unique identifier of an account, typically the account's Address. The request returns channels where this account is the channel's owner/source. This is a positional parameter.
* [_string_] **Role** | Whether the address refers to a 'gateway' or 'user'. Recommendations depend on the role of the account. Issuers must have DefaultRipple enabled and must disable NoRipple on all trust lines. Users should have DefaultRipple disabled, and should enable NoRipple on all trust lines.
* [_switch_] **Transactions** | (optional) If true, include an array of suggested transactions, as JSON objects, that you can sign and submit to fix the problems. Defaults to false.
* [_Int32_] **Limit** | (optional) Limit the number of transactions to retrieve. The server is not required to honor this value. Must be within the inclusive range 10 to 400. Defaults to 10.
* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-NoRippleCheck "rpbvDUFjb1RZYfMGoy8ki8itHNEXaeCALE" -Role "user"
```

***

### Get-Ledger

> Retrieve information about the public ledger.

* [_string_] **Hash** | (optional) A 20-byte hex string for the ledger version to use.
* [_string_] / [_Int32_] **LedgerIndex** | (optional) The sequence number of the ledger to use, or a shortcut string to choose a ledger automatically.
* [_switch_] **Transactions** | (optional) If true, return information on transactions in the specified ledger version. Defaults to false. Ignored if you did not specify a ledger version.
* [_switch_] **Expand** | (optional) Provide full JSON-formatted information for transaction/account information instead of only hashes. Defaults to false. Ignored unless you request transactions, accounts, or both.
* [_switch_] **Binary** | (optional) If true, and transactions and expand are both also true, return transaction information in binary format (hexadecimal string) instead of JSON format.
* [_switch_] **Queue** | (optional) If true, and the command is requesting the current ledger, includes an array of queued transactions in the results.
* [_switch_] **OwnerFunds** | (optional) If true, include owner_funds field in the metadata of OfferCreate transactions in the response. Defaults to false. Ignored unless transactions are included and expand is true.
* [_switch_] **ToString** | (optional) Toggles whether to return readable JSON to the console instead of a PS object. Defaults to false.

```powershell
Get-Ledger -Hash "B0A671FD11208EDBBE390A146C69F6D7DDFFFAF2589DBF6310BD5F795C43BA15" -ToString
```

***