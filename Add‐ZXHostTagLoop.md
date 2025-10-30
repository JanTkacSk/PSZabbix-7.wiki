# Examples
## Example 1: Add a tag to a list of hosts
```powershell

$List = Get-Content C:\Temp\TestHostList.txt | ForEach-Object {$_.Trim()}    # get a list of hosts, trim the whitespaces
Add-ZXHostTagLoop -HostName $List -TagName "test" -TagValue "test3"          # add the same tag to each host
```  

**Output**

```Powershell
Transcript started, output file is C:\Users\jan.tkac\Documents\Add-ZXHostTagLoop.Transcript.20251021134257.txt

Output json object is written in C:\Users\jan.tkac\Documents\Add-ZXHostTagLoop.20251021134257.json
Index ZXHost     ResultData
----- ------     ----------
    0 zbx_test   {18659}
    1 zbx_test_1 {19282}
    2 zbx_test_2 {19283}
    3 zbx_test_3 {19284}
    4 zbx_test_4 {19285}
    5 zbx_test_5 {19286}

Transcript stopped, output file is C:\Users\jan.tkac\Documents\Add-ZXHostTagLoop.Transcript.20251021134257.txt
```