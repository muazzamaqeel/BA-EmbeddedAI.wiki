```powershell

# FaceID + Detector + App + GUI flash (STM32N6570-DK) — FULL SCRIPT
$ErrorActionPreference = 'Stop'

# --- External loader (xSPI on N6570-DK) ---
$env:DKEL = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"

# --- Absolute paths (edit if your tree differs) ---
$FSBL   = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\ai_fsbl.hex"                                   # XSPI init at boot
$DETHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\network_data-dk.hex"                           # DETECTOR weights @ 0x7100_0000
$APPHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\STM32CubeIDE\STM32N6570-DK\Debug\x-cube-n6-ai-people-detection-tracking-dk.hex" # Your latest app
$RECBIN = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Model\FaceRecFiles\st_ai_output\face_recognition_data.bin"

# --- TouchGFX GUI binary ---
$GUIBIN = "C:\STM32_FaceRecognition\GUI\BA_GUI\STM32CubeIDE\Appli\Debug\STM32N6570-DK_Appli.bin"

if (-not (Test-Path $RECBIN)) { throw "FaceID bin not found: $RECBIN" }
if (-not (Test-Path $GUIBIN)) { throw "GUI bin not found: $GUIBIN" }

# --- 1) FSBL (keeps XSPI mapping + timings set) ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$FSBL" -v

# --- 2) Detector weights @ 0x71000000 ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$DETHEX" -v

# --- 3) FaceID weights @ 0x71040000 ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -w "$RECBIN" 0x71040000 -v

# --- 4) AI backend firmware (.hex) ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$APPHEX" -v

# --- 5) GUI firmware (.bin) @ 0x72000000 ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -w "$GUIBIN" 0x72000000 -v

# --- 6) Quick verifications (non-destructive) ---
# Detector head
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71000000 16

# FaceID head
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r8  0x71040000 64
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71040100 16
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71041000 16

# GUI head
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x72000000 16

# --- 7) Full readback/compare for FaceID block ---
$size = (Get-Item "$RECBIN").Length
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -u 0x71040000 $size .\readback.bin
fc.exe /b .\readback.bin "$RECBIN"

```