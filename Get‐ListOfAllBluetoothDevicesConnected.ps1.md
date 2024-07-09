To create a PowerShell script that identifies all Bluetooth devices connected to your system, you can use the following script. This script uses the `Get-PnpDevice` cmdlet to list all connected Bluetooth devices.

```powershell
# Get all connected PnP devices
$devices = Get-PnpDevice -Class Bluetooth

# Filter out only connected devices
$connectedDevices = $devices | Where-Object { $_.Status -eq 'OK' }

# Display the connected Bluetooth devices
if ($connectedDevices) {
    Write-Output "Connected Bluetooth Devices:"
    $connectedDevices | ForEach-Object {
        Write-Output "---------------------------------"
        Write-Output "Device ID: $($_.DeviceID)"
        Write-Output "Name: $($_.FriendlyName)"
        Write-Output "Status: $($_.Status)"
    }
} else {
    Write-Output "No connected Bluetooth devices found."
}
```

This script will list all Bluetooth devices and filter out only those with a status of 'OK', which indicates that they are connected. 

Here's a breakdown of the script:

1. `Get-PnpDevice -Class Bluetooth`: Retrieves all Plug and Play devices of the Bluetooth class.
2. `Where-Object { $_.Status -eq 'OK' }`: Filters the devices to include only those that are connected (status 'OK').
3. `ForEach-Object { ... }`: Iterates over each connected device and displays its ID, name, and status.

To run the script, follow these steps:

1. Open a text editor (e.g., Notepad) and paste the script into it.
2. Save the file with a `.ps1` extension, for example, `Get-BluetoothDevices.ps1`.
3. Open PowerShell with administrative privileges.
4. Navigate to the directory where you saved the script.
5. Run the script by typing `.\Get‐ListOfAllBluetoothDevicesConnected.ps1`.

Make sure to run PowerShell as an administrator to ensure it has the necessary permissions to access device information.