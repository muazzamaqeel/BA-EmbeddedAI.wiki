```powershell

param (
    [string]$PictureName
)

# --- Check input ---
if (-not $PictureName) {
    $PictureName = Read-Host "Enter the name of the BMP file (e.g. Bg.bmp)"
}

if (-not (Test-Path $PictureName)) {
    Write-Error "File not found: $PictureName"
    exit 1
}

# --- Setup ---
$BaseName = [System.IO.Path]::GetFileNameWithoutExtension($PictureName)
$ResizedBMP = "$BaseName`_stm32.bmp"
$BinFile    = "$BaseName.bin"

# --- Convert to STM32-compatible BMP3 (800x480, no compression) ---
magick "$PictureName" -resize 800x480! -depth 8 -type truecolor -compress none BMP3:"$ResizedBMP"

if (-not (Test-Path $ResizedBMP)) {
    Write-Error "Failed to create resized BMP!"
    exit 1
}

# --- Rename to BIN for flashing ---
Copy-Item "$ResizedBMP" "$BinFile" -Force

# --- Paths ---
$Loader = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"

# --- Flash ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG `
  -el "$Loader" `
  -w "$BinFile" 0x77E00000 -v

```


```powershell
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG `
  -el "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr" `
  -w "2.bin" 0x77E00000 -v
```

```powershell
#Admin-Mode
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG `
  -el "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr" `
  -w "1.bin" 0x779C7000 -v
```powershell