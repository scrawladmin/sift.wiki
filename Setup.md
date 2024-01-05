### Install   

   * Download, and Extract 
   * may need to unblock zip/files `gci -r | Unblock-File`, 
   * Create PS user profile. `New-Item -path $profile -type file –force`   
    - Default profile path location is in `C:\Users\User\Documents\WindowsPowerShell` for PS5   
    - Default profile path location is in `C:\Users\User\Documents\PowerShell` for PS7   
    - add Sift folder path to Profile `$env:Path += ";C:\Path\To\Sift"`
### API Keys
   * Create Accounts with API providers links on home page and collect API keys
   * Use command sift -addkey -"PROVIDER" ie. `sift -addkey -neutrino` Use last switch to specify each provider
   * Create MASTERPASSWORD, use same for each entered KEY. Used as salt to encrypt keys for storing
   * some settings located in functions/fn_Settings.ps1
   * Close PowerShell
### Use
   * Launch PowerShell
   * use unlock command to load API keys `sift -unlock`
   * Ready to use. TIP: supports tab completion
   * [Examples](https://github.com/scrawladmin/sift/blob/main/sift.ps1)
   * API output available in log folder 
   * API keys will be cached until PS exits
   


