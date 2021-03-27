Currently it is not possible to natively add System Tray support to Ajour due to [upstream](https://github.com/hecrj/iced/issues/124). However, Kuz @ EU-Minahonda has made a PowerShell script which wraps Ajour, and adds such capabilities.

![](https://i.imgur.com/FExtOpb.png)

## Steps

1. Copy the script from [Script](#script)
2. Save it as `ajour.ps1`
3. Place the file next to `ajour.exe`
4. Right click `ajour.ps1` and Run with PowerS### hell


## Script

```powershell
# This Script is meant to run Ajour with System tray capabilities.
#
# Script by Kuz @ EU-Minahonda

Add-Type -AssemblyName 'System.Windows.Forms'
Add-Type -Name Window -Namespace Console -MemberDefinition '
    [DllImport("Kernel32.dll")]
    public static extern IntPtr GetConsoleWindow();

    [DllImport("user32.dll")]
    public static extern bool ShowWindow(IntPtr hWnd, Int32 nCmdShow);
'
 
function Start-ShowConsole {
    $PSConsole = [Console.Window]::GetConsoleWindow()
    [Console.Window]::ShowWindow($PSConsole, 5)
}
 
function Start-HideConsole {
    $PSConsole = [Console.Window]::GetConsoleWindow()
    [Console.Window]::ShowWindow($PSConsole, 0)
}

function Set-WindowStyle {
    param(
        [Parameter()]
        [ValidateSet('HIDE', 'MINIMIZE', 'RESTORE', 'SHOW')]
        $Style = 'SHOW',
        [Parameter()]
        $MainWindowHandle = (Get-Process -Id $aPID).MainWindowHandle
    )
    $WindowStates = @{
        HIDE     = 0
        RESTORE  = 9
        SHOW     = 5
        MINIMIZE = 6
    }
    $Win32ShowWindowAsync = Add-Type -memberDefinition @" 
    [DllImport("user32.dll")] 
    public static extern bool ShowWindowAsync(IntPtr hWnd, int nCmdShow);
"@ -name 'Win32ShowWindowAsync' -namespace Win32Functions -passThru

    $Win32ShowWindowAsync::ShowWindowAsync($MainWindowHandle, $WindowStates[$Style]) | Out-Null
}

function New-MenuItem {
    param(
        [string]
        $Text = "Kuz @ EU-Minahonda",

       	$MaxAjour = 0,
        $MinAjour = 0,
        $ExitOnly = 0
    )

    $MenuItem = New-Object System.Windows.Forms.MenuItem
    if ($Text) {
        $MenuItem.Text = $Text
    }

    if ($MaxAjour -and ( !$ExitOnly -and !$MinAjour)) {
        $MenuItem.Add_Click( {
                if ( $global:dispVisib -ne 1 ) {
                    Write-Error "O = $global:dispHidden -- V = $global:dispVisib -- AHWND = $global:ahwnd"

                    $global:dispHidden = 0
                    $global:dispVisib = 1
                    Set-WindowStyle -MainWindowHandle $global:ahwnd -Style SHOW
                    Set-WindowStyle -MainWindowHandle $global:ahwnd -Style RESTORE
                }
            })
    }

    if ($MinAjour -and ( !$MaxAjour -and !$ExitOnly)) {
        $MenuItem.Add_Click( {
                if ( $global:dispHidden -ne 1 ) {
                    Do {
                        $global:ahwnd = (Get-Process -Id $aPID.Id).MainWindowHandle
                    }
                    While ( $global:ahwnd -eq 0 )
                    Write-Error "O = $global:dispHidden -- V = $global:dispVisib -- AHWND = $global:ahwnd"

                    $global:dispHidden = 1
                    $global:dispVisib = 0
                    Set-WindowStyle -MainWindowHandle $global:ahwnd -Style HIDE
                }
            })
    }

    if ($ExitOnly -and ( !$MaxAjour -and !$MinAjour)) {
        $MenuItem.Add_Click( {
                Stop-Process -Id $aPID.Id -force
                $Form.Close()
                Stop-Process -Id $PID
            })
    }

    $MenuItem
}

$Form = New-Object System.Windows.Forms.Form

$Form.BackColor = "Magenta"
$Form.TransparencyKey = "Magenta"
$Form.ShowInTaskbar = $false
$Form.FormBorderStyle = "None"
$SystrayLauncher = New-Object System.Windows.Forms.NotifyIcon
$SystrayIcon = [System.Drawing.Icon]::ExtractAssociatedIcon("ajour.exe")
$SystrayLauncher.Icon = $SystrayIcon
$SystrayLauncher.Text = "Ajour"
$SystrayLauncher.Visible = $true

$ContextMenu = New-Object System.Windows.Forms.ContextMenu
Start-HideConsole

$aPID = Start-Process -WindowStyle minimized -FilePath ".\ajour.exe" -passthru
Do { $global:ahwnd = (Get-Process -Id $aPID.Id).MainWindowHandle } While ( $global:ahwnd -eq 0 )

$global:dispHidden = 1
$global:dispVisib = 0

$DisplayAjour = New-MenuItem -Text "Display Ajour" -MaxAjour 1
$HideAjour = New-MenuItem -Text "Hide Ajour" -MinAjour 1
$ExitLauncher = New-MenuItem -Text "Exit Ajour" -ExitOnly 1
$ContextMenu.MenuItems.AddRange($DisplayAjour)
$ContextMenu.MenuItems.AddRange($HideAjour)
$ContextMenu.MenuItems.AddRange($ExitLauncher)
$SystrayLauncher.ContextMenu = $ContextMenu
$global:ahwnd = 0
Do { $global:ahwnd = (Get-Process -Id $aPID.Id).MainWindowHandle } While ( $global:ahwnd -ne (Get-Process -Id $aPID.Id).MainWindowHandle )
Set-WindowStyle -MainWindowHandle (Get-Process -Id $aPID.Id).MainWindowHandle -Style HIDE

$Form.ShowDialog() > $null
Start-ShowConsole
```