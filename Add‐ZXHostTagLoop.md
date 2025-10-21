```Powershell
$List = (Get-Content C:\Temp\TestHostList.xlsx).trim()
Add-ZXHostTagLoop -HostName $List -TagName "test" -TagValue "test3"
```  