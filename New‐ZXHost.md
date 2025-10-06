# Examples
## Example 1: Create multiple test hosts
```powershell

$ZXHost = Get-ZXHost -Name "zbx_test"                           # get teplate host
$HostTemplate = Copy-ZXHostProperties -HostID $ZXHost.hostid    # copy editable properties of the template host

$Result = @()                                           # initiate $Result variable
for ($i=1; $i -le 5; $i++){
    $Name = "zbx_test_$i"                               # new host name variable
    $HostTemplate.host = $Name                          # change host name in the template
    $HostTemplate.name = $Name                          # change visible name in the template
    $HostTemplate.interfaces[0].dns = $Name             # change interface dns in the template
    $HostTemplate.interfaces[0].useip = "0"             # change ip/dns usage in the template
    $ZbxHost = New-ZXHost -Properties $HostTemplate     # create the new host
    ($IterationResult = [PSCustomObject]@{              # save iteration result in a variable, display it by wrapping it in ()
        "Host"= $Name; 
        "NewHostID" = if ($ZbxHost.hostids){$ZbxHost.hostids};
        "Error" = if ($ZbxHost.error){$ZbxHost.error}
    })
    #$IterationResult                                   # display the iteration result
    $Result+=$IterationResult                           # add the iteration result to overall result
}

```


**Output**<br>
_New hostid value means the host was successfully created._
```powershell

Host       NewHostID Error
----       --------- -----
zbx_test_1 18654
zbx_test_2 18655
zbx_test_3 18656
zbx_test_4 18657
zbx_test_5 18658

```

# Parameters