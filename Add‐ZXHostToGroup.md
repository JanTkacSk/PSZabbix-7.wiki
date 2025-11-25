# Examples
## Example 1: Add a host(s) to group(s)
```powershell

$List = Get-Content C:\Temp\TestHostList.txt | ForEach-Object {$_.Trim()}
$ZXHosts = Get-ZXHost -Name $List
$Groups = Get-ZXHostGroup -Name "test1","test2"
Add-ZXHostToGroup -HostID $ZXHosts.hostid -GroupID $Groups.groupid

```  

**Output**

```Powershell
groupids
--------
{184, 185}
```