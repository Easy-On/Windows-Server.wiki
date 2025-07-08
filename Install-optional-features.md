## Desktop experience

1. Open **Settings**.
1. In Settings, click **System**.
1. In System, click **Optional features**.
1. In Optional features, click the button **View features**.
1. In Add an optional feature, use the text field **Find an available optional feature** to search for the optional feature and activate the check box. Click **Next**.
1. Click **Install**.
1. If required, restart the computer.

## PowerShell

Perform these steps on CL1.

1. Start **Terminal (Admin)**.
1. Add the windows capabilities

    ````powershell
    <# 
        Add-WindowsCapability does not support wildcards. Therefore, we use
        pipelines with the Get | Add pattern
    #>

    # Replace the string in the following line with the name of the optional feature to install
    $name = 'Name of feature'

    Get-WindowsCapability -Online -Name $name |
    Add-WindowsCapability -Online 
    ````