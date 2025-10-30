# Examples
## Example 1: Remove a tag without entering a tag value
```powershell

$List = Get-Content C:\Temp\TestHostList.txt | ForEach-Object {$_.Trim()}    # get a list of hosts, trim the whitespaces
Remove-ZXHostTagLoop -HostName $List -TagName "test" -Force                  # remove all the tags named "test" regardless of the value
```  

**Output**

```Powershell
Transcript started, output file is C:\Users\jan.tkac\Documents\Remove-ZXHostTagLoop.Transcript.20251021134257.txt

Index ZXHost     ResultData
----- ------     ----------
    0 zbx_test   {18659}
    1 zbx_test_1 {19282}
    2 zbx_test_2 {19283}
    3 zbx_test_3 {19284}
    4 zbx_test_4 {19285}
    5 zbx_test_5 {19286}
Output json object is written in C:\Users\jan.tkac\Documents\Remove-ZXHostTagLoop.20251021134257.json
Transcript stopped, output file is C:\Users\jan.tkac\Documents\Remove-ZXHostTagLoop.Transcript.20251021134257.txt
```