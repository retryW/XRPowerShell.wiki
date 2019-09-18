
Below you will find a full list of implemented methods/functions, including their function and any default values.

**XRPowerShell** is made of a single PowerShell module (.psm1 file) containing multiple functions, as well as a few global variables, such as the webSocket id.

## Function list

### Connection functions
* Connect-XRPL
* Disconnect-XRPL

### Server functions
* Get-ServerInfo
* Get-ServerState

### Utility functions
* Get-Fee
* Ping-Server
* Format-txJSON

### Account functions
* Get-AccountChannels
* Get-AccountCurrencies
* Get-AccountInfo
* Get-AccountLines
* Get-AccountObjects
* Get-AccountOffers
* Get-AccountTx
* Get-GatewayBalances
* Get-NoRippleCheck

### Ledger functions
* Get-Ledger
* Get-LedgerCurrent
* Get-LedgerClosed
* Get-LedgerData
* Get-LedgerEntry (Not yet implemented)

### Transaction functions
* Submit-Transaction
* Submit-MultiSigned
* Get-Transaction
* Send-CustomTx