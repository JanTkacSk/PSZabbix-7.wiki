## Crate multiple test hosts

**Start new session and save the URL/token pair (prompt for password and url, token is saved in encrypted form on a disk)**
```powershell
$Result = @()                                           # initiate $Result variable
for ($i=1; $i -le 10; $i++){
    $Name = "zbx_test_$i"                               # new host name variable
    $HostTemplate.host = $Name                          # change host name in the template
    $HostTemplate.name = $Name                          # change visible name in the template
    $HostTemplate.interfaces[0].ip = "192.168.0.$i"     # change interface ip in the template
    $HostTemplate.status = "1"                          # change host status in the template, 1 - disabled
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
