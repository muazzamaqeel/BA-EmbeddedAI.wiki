

```powershell

param (
    [uint64]$StartAddr = 0x70000000,   # base address of NOR on STM32N6570
    [uint64]$TotalSize = 0x8000000,    # 128 MB NOR size
    [uint64]$BlockSize = 0x10000       # 64 KB blocks (sector size)
)

$Loader   = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"
$WorkDir  = "C:\FlashDump"
New-Item -ItemType Directory -Force -Path $WorkDir | Out-Null

$EndAddr = $StartAddr + $TotalSize
$dumpFile = Join-Path $WorkDir "temp_block.bin"

# Track merged ranges
$currentState = $null
$rangeStart   = $StartAddr

# Totals
$totalUsed  = 0
$totalEmpty = 0

function Format-Size($bytes) {
    if ($bytes -ge 1MB) { return ("{0:N2} MB" -f ($bytes / 1MB)) }
    elseif ($bytes -ge 1KB) { return ("{0:N2} KB" -f ($bytes / 1KB)) }
    else { return ("{0} B" -f $bytes) }
}

Write-Host ("Scanning flash from 0x{0:X8} to 0x{1:X8} ..." -f $StartAddr, $EndAddr)

for ($addr = $StartAddr; $addr -lt $EndAddr; $addr += $BlockSize) {
    # Read one block into a temp file (NOTE: size in DECIMAL, not hex string)
    & STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $Loader `
        -r ("0x{0:X}" -f $addr) $BlockSize $dumpFile | Out-Null

    if (-not (Test-Path $dumpFile)) { continue }

    $bytes = [System.IO.File]::ReadAllBytes($dumpFile)
    Remove-Item $dumpFile -Force

    if ($bytes.Length -eq 0) { continue }

    # Check if all bytes are 0xFF (empty)
    $allFF = $true
    foreach ($b in $bytes) {
        if ($b -ne 0xFF) { $allFF = $false; break }
    }

    $state = if ($allFF) { "EMPTY" } else { "USED" }

    # First block → initialize
    if ($currentState -eq $null) {
        $currentState = $state
        $rangeStart = $addr
    }
    # If state changes → close previous range and start new
    elseif ($state -ne $currentState) {
        $rangeEnd = $addr - 1
        $size = ($rangeEnd - $rangeStart + 1)
        $sizeStr = Format-Size $size
        Write-Output ("[{0}] 0x{1:X8} - 0x{2:X8} : {3}" -f $sizeStr, $rangeStart, $rangeEnd, $currentState)

        if ($currentState -eq "USED") { $totalUsed += $size } else { $totalEmpty += $size }

        $currentState = $state
        $rangeStart = $addr
    }
}

# Print last range
if ($currentState -ne $null) {
    $rangeEnd = $EndAddr - 1
    $size = ($rangeEnd - $rangeStart + 1)
    $sizeStr = Format-Size $size
    Write-Output ("[{0}] 0x{1:X8} - 0x{2:X8} : {3}" -f $sizeStr, $rangeStart, $rangeEnd, $currentState)

    if ($currentState -eq "USED") { $totalUsed += $size } else { $totalEmpty += $size }
}

# Summary
Write-Output ""
Write-Output "===== SUMMARY ====="
Write-Output ("Total USED : {0}" -f (Format-Size $totalUsed))
Write-Output ("Total EMPTY: {0}" -f (Format-Size $totalEmpty))
Write-Output ("Total FLASH: {0}" -f (Format-Size ($totalUsed + $totalEmpty)))
