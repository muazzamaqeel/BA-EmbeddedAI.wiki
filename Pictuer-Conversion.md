```powershell

magick Bg_resized.bmp -depth 8 -flip rgb:Bg_resized.rgb
```

```powershell
$inFile  = "Bg_resized.rgb"
$outFile = "Bg_resized.raw"

$bytes = Get-Content -Encoding Byte $inFile
$out = New-Object System.Collections.Generic.List[Byte]

for ($i=0; $i -lt $bytes.Length; $i+=3) {
    $r = $bytes[$i]   -shr 3
    $g = $bytes[$i+1] -shr 2
    $b = $bytes[$i+2] -shr 3
    $val = ($r -shl 11) -bor ($g -shl 5) -bor $b
    $out.Add($val -band 0xFF)        # Low byte
    $out.Add(($val -shr 8) -band 0xFF) # High byte
}

[System.IO.File]::WriteAllBytes($outFile, $out.ToArray())
```

```powershell
param(
    [string]$inputFile = "Bg.jpg",
    [string]$basename  = "Bg_resized",
    [int]$width = 800,
    [int]$height = 480
)

# Step 1. Resize & export as RGB888
magick $inputFile -resize ${width}x${height}! -depth 8 -flip rgb:"$basename.rgb"

# Step 2. Convert RGB888 → RGB565
$inFile  = "$basename.rgb"
$outFile = "$basename.raw"

$bytes = Get-Content -Encoding Byte $inFile
$out = New-Object System.Collections.Generic.List[Byte]

for ($i=0; $i -lt $bytes.Length; $i+=3) {
    $r = $bytes[$i]   -shr 3
    $g = $bytes[$i+1] -shr 2
    $b = $bytes[$i+2] -shr 3
    $val = ($r -shl 11) -bor ($g -shl 5) -bor $b
    $out.Add($val -band 0xFF)          # low byte
    $out.Add(($val -shr 8) -band 0xFF) # high byte
}

[System.IO.File]::WriteAllBytes($outFile, $out.ToArray())
Write-Host "RGB565 raw saved to $outFile"

# Step 3. Create C header with array
$cFile = "$basename.c"
$hFile = "$basename.h"

"const unsigned char ${basename}_data[] = {" | Out-File $cFile
$bytesHex = $out | ForEach-Object { "0x{0:X2}," -f $_ }
$bytesHex | Out-File -Append $cFile
"};" | Out-File -Append $cFile

"#pragma once`nextern const unsigned char ${basename}_data[];" | Out-File $hFile

Write-Host "C array saved to $cFile and $hFile"






#Flash

```powershell

STM32_Programmer_CLI -c port=SWD -el "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr" -w Bg_resized.bin 0x70000000
