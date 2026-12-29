# Wan 2.1 with WanGP — Windows system check

Check your CPU, NVIDIA GPU, video memory, RAM, storage, Windows version and available command-line tools before installing WanGP. This read-only script makes no system changes.

## Run the check

1. Open **PowerShell** from the Windows Start menu.
2. Click **Copy** in the upper-right corner of the code block below.
3. Paste the entire block into PowerShell and press **Enter**.
4. Wait for **INSPECTION COMPLETE**.

```powershell
Write-Host "`n========== SYSTEM =========="

Get-CimInstance Win32_ComputerSystem |
Select-Object Manufacturer, Model,
@{Name="RAM_GB";Expression={
[math]::Round($_.TotalPhysicalMemory/1GB,2)
}}

Write-Host "`n========== PROCESSOR =========="

Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores,
NumberOfLogicalProcessors, MaxClockSpeed

Write-Host "`n========== GPU =========="

nvidia-smi

Write-Host "`n========== GPU MEMORY =========="

nvidia-smi --query-gpu=name,driver_version,memory.total,memory.free,memory.used --format=csv

Write-Host "`n========== RAM MODULES =========="

Get-CimInstance Win32_PhysicalMemory |
Select-Object Manufacturer, Speed,
@{Name="Capacity_GB";Expression={
$_.Capacity/1GB
}}

Write-Host "`n========== STORAGE =========="

Get-Volume |
Where-Object {$_.DriveLetter} |
Select-Object DriveLetter, FileSystemLabel,
@{Name="Total_GB";Expression={
[math]::Round($_.Size/1GB,2)
}},
@{Name="Free_GB";Expression={
[math]::Round($_.SizeRemaining/1GB,2)
}}

Write-Host "`n========== WINDOWS =========="

Get-CimInstance Win32_OperatingSystem |
Select-Object Caption, Version, OSArchitecture

Write-Host "`n========== SOFTWARE =========="

foreach ($tool in @("python","git","conda","ffmpeg","nvcc")) {
    $command = Get-Command $tool -ErrorAction SilentlyContinue

    if ($command) {
        Write-Host "$tool : FOUND"
    } else {
        Write-Host "$tool : NOT FOUND"
    }
}

Write-Host "`n========== INSPECTION COMPLETE =========="
```

## Read the results

- **GPU MEMORY** shows total, free and used video memory. If PowerShell cannot find `nvidia-smi`, check whether the machine has an NVIDIA GPU and its driver is installed.
- **SOFTWARE** shows which commands PowerShell can find in the current session. A tool marked `NOT FOUND` may still be installed in another environment.
- **INSPECTION COMPLETE** means the script reached the end. Review any errors before deciding whether the machine can run Wan 2.1.

Before posting results in a public GitHub issue, remove any private drive labels, usernames or application paths.
