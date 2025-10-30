# Examples
## Example 1: Remove a tag from a list of hosts regardless of the tag value
```powershell

$List = Get-Content C:\Temp\TestHostList.txt | ForEach-Object {$_.Trim()}    # get a list of hosts, trim the whitespaces
Remove-ZXHostTagLoop -HostName $List -TagName "test" -TagValue "test3"       # Remove a tag from a list of hosts regardless of the tag value
```  

**Output**

```Powershell
Transcript started, output file is C:\Users\jan.tkac\Documents\Remove-ZXHostTagLoop.Transcript.20251030135922.txt

Index ZXHost       ResultData    
----- ------       ----------    
    0 test1        Host not found
    1 test2        Host not found
    2 test3,       Host not found
    3 zbx_test_1   {512092}   
Output json object is written in C:\Users\jan.tkac\Documents\Remove-ZXHostTagLoop.20251030135922.json      
Transcript stopped, output file is C:\Users\jan.tkac\Documents\Remove-ZXHostTagLoop.Transcript.20251030135922.txt

```