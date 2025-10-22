
---

# AI Model Setup and Runtime Debugging

This section documents the process of running the AI model on the STM32N6570-DK board with a live camera feed, including the challenges faced with the FSBL (First Stage Boot Loader) and how I verified that network weights were correctly mapped into external XSPI memory.

---

## The Issue

When I first tried running my AI model at runtime (e.g., BlazeFace or Face Recognition pipeline) with a **camera input feed**, I could not read the model weights correctly from memory.

* The **FSBL stage** did not properly configure the XSPI external memory region, so the runtime could not access the weights and biases stored in the generated `network.c` / `network_data.c` files.
* As a result, the inference failed during the first frames, because the model parameters were not aligned in memory.

---

## The Workaround

To debug whether my model weights and biases were actually present in XSPI memory, I wrote a small check function:

```c
static void xspi_quick_check(void)
{
    volatile const uint32_t *pA = (const uint32_t*)0x71000000u;  // XSPI base address
    volatile const uint32_t *pB = (const uint32_t*)0x71028590u;  // A_vector (scale) from network.c
    volatile const uint32_t *pC = (const uint32_t*)0x71027FA0u;  // C_vector (bias)  from network.c

    printf("[XSPI] 71000000: %08lX %08lX %08lX %08lX\r\n", pA[0], pA[1], pA[2], pA[3]);
    printf("[XSPI] 71028590: %08lX %08lX %08lX %08lX\r\n", pB[0], pB[1], pB[2], pB[3]);
    printf("[XSPI] 71027FA0: %08lX %08lX %08lX %08lX\r\n", pC[0], pC[1], pC[2], pC[3]);
}
```

### What it does:

* Reads **raw words** from the XSPI memory-mapped region.
* Confirms that weights (`A_vector`) and biases (`C_vector`) are actually loaded at runtime.
* Prints the first few values so I can confirm they match what was generated in the model’s `network.c`.

---

## Why This Was Needed

* During FSBL flashing, sometimes **weights were not properly mapped** into external flash (`0x71000000` region).
* By adding this quick check, I could validate **before running inference** that the model data is indeed accessible.
* This eliminated confusion between:

  * A **camera pipeline issue** (wrong RGB565 → float conversion), and
  * A **memory mapping issue** (weights not loaded).

---

## Outcome

* After confirming the memory contents with `xspi_quick_check()`, I was able to continue with camera feed inference.
* This ensured my AI model actually received **valid parameters** at runtime.
* The FSBL problem was isolated as a **memory init sequence issue**, not an AI runtime bug.

---
Steps To Flash the AI-Model Correctly

```powershell
# 1. First Stage Boot Loader (FSBL)
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -hardRst -w Binary/ai_fsbl.hex

# 2. Network Parameters and Biases (weights into XSPI @ 0x71000000)
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -hardRst -w Binary/network_data-dk.hex

# 3. Application Firmware
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -hardRst -w Binary/x-cube-n6-ai-people-detection-tracking-dk.hex
```

---
Verfication if the Model was Flashed Correctly

```powershell
$env:DKEL = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"

# Base XSPI region
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r32 0x71000000 16

# Known Weights block (A_vector)
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r32 0x71028590 16

# Known Bias block (C_vector)
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r32 0x71027FA0 16
```


New Update - Full Flashing Process (App + 2 Models)

```powershell
# --- External loader (xSPI on N6570-DK) ---
$env:DKEL = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"

# --- Absolute paths (edit if your tree differs) ---
$FSBL   = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\ai_fsbl.hex"                                   # XSPI init at boot
$DETHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\network_data-dk.hex"                           # DETECTOR weights @ 0x7100_0000
$APPHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\STM32CubeIDE\STM32N6570-DK\Debug\x-cube-n6-ai-people-detection-tracking-dk.hex" # Your latest app
# --- FaceID weights produced by your converter ---
# Copy .raw -> .bin because Programmer won't take .raw
$RECRAW = "C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main\input_models\Way\converted_models\stedgeai_raw\face_recognition_atonbuf.xSPI2.raw"
$RECBIN = "C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main\input_models\Way\converted_models\stedgeai_raw\face_recognition_atonbuf.xSPI2.bin"
Copy-Item "$RECRAW" "$RECBIN" -Force




# --- 1) FSBL (keeps XSPI mapping + timings set) ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -hardRst -w $FSBL -v

# --- 2) (Optional) Detector weights; skip if already there and OK ---
# Writes ONLY the detector blob at 0x71000000. Does not touch 0x71040000.
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -hardRst -w $DETHEX -v

# --- 3) FaceID weights @ 0x71040000 (does NOT overwrite detector) ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -w $RECBIN 0x71040000 -v

# --- 4) Firmware: your latest .hex from Debug ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -hardRst -w $APPHEX -v

# --- 5) Quick verifications (non-destructive) ---
# Detector head (should be the familiar non-zero words)
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r32 0x71000000 16

# FaceID head (padding zeros are normal), peek deeper for non-zero floats/words
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r8  0x71040000 64
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r32 0x71040100 16
STM32_Programmer_CLI -c port=SWD mode=UR -el $env:DKEL -r32 0x71041000 16

# --- 6) Full readback/compare for FaceID block (strong verification) ---
# 13593736 = size of your merged facerec_weights.bin
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el $env:DKEL -u 0x71040000 13593736 .\readback.bin
fc.exe /b .\readback.bin $RECBIN
```

# With Face Rec
```powershell
# FaceID + Detector + App flash (STM32N6570-DK) — FULL SCRIPT
$ErrorActionPreference = 'Stop'

# --- External loader (xSPI on N6570-DK) ---
$env:DKEL = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"

# --- Absolute paths (edit if your tree differs) ---
$FSBL   = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\ai_fsbl.hex"                                   # XSPI init at boot
$DETHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\network_data-dk.hex"                           # DETECTOR weights @ 0x7100_0000
$APPHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\STM32CubeIDE\STM32N6570-DK\Debug\x-cube-n6-ai-people-detection-tracking-dk.hex" # Your latest app

# --- FaceID weights (.bin) produced by ST Edge AI (st-ai C API) ---
$RECBIN = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Model\FaceRecFiles\st_ai_output\face_recognition_data.bin"
if (-not (Test-Path $RECBIN)) { throw "FaceID bin not found: $RECBIN" }

# --- 1) FSBL (keeps XSPI mapping + timings set) ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$FSBL" -v

# --- 2) (Optional) Detector weights; skip if already there and OK ---
# Writes ONLY the detector blob at 0x71000000. Does not touch 0x71040000.
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$DETHEX" -v

# --- 3) FaceID weights @ 0x71040000 (does NOT overwrite detector) ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -w "$RECBIN" 0x71040000 -v

# --- 4) Firmware: your latest .hex from Debug ---
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$APPHEX" -v

# --- 5) Quick verifications (non-destructive) ---
# Detector head (should be the familiar non-zero words)
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71000000 16

# FaceID head (padding zeros are normal), peek deeper for non-zero floats/words
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r8  0x71040000 64
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71040100 16
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71041000 16

# --- 6) Full readback/compare for FaceID block (strong verification) ---
$size = (Get-Item "$RECBIN").Length
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -u 0x71040000 $size .\readback.bin
fc.exe /b .\readback.bin "$RECBIN"




MEMORY
{
  AXISRAM1_2_S (xrw) : ORIGIN = 0x34000400, LENGTH = 2047K
  PSRAM        (xrw) : ORIGIN = 0x91000000, LENGTH = 16M
}



###Face Dec

```powershell

# FaceID + Detector + App flash (STM32N6570-DK) — FINAL VERIFIED SCRIPT
$ErrorActionPreference = 'Stop'

# --- External loader (xSPI on N6570-DK) ---
$env:DKEL = "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr"

# --- Absolute paths (update if your structure differs) ---
$FSBL   = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Binary\ai_fsbl.hex"   # Initializes xSPI/NOR mapping
$DETBIN = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Model\network_atonbuf.xSPI2.bin" # Face Detection model
$RECBIN = "C:\STM32_FaceRecognition\BA-EmbeddedAI\Model\FaceRecFiles\st_ai_output\face_recognition_data.bin" # Face Recognition model
$APPHEX = "C:\STM32_FaceRecognition\BA-EmbeddedAI\STM32CubeIDE\STM32N6570-DK\Debug\x-cube-n6-ai-people-detection-tracking-dk.hex" # Main firmware

# --- Check files exist ---
foreach ($file in @($FSBL, $DETBIN, $RECBIN, $APPHEX)) {
    if (-not (Test-Path $file)) {
        throw "❌ Missing required file: $file"
    }
}

Write-Host "`n============================================="
Write-Host " STM32N6570-DK FULL FLASH SCRIPT (FSBL + DET + FACEID + APP)"
Write-Host "=============================================`n"

# --- 1) FSBL ---
Write-Host "➡️  Flashing FSBL..."
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$FSBL" -v
if ($LASTEXITCODE -ne 0) { throw "FSBL flash failed!" }

Start-Sleep -Seconds 2

# --- 2) Face Detection model (Detector) ---
Write-Host "`n➡️  Flashing Face Detection model @ 0x71000000..."
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -w "$DETBIN" 0x71000000 -v
if ($LASTEXITCODE -ne 0) { throw "Detector model flash failed!" }

Start-Sleep -Seconds 1

# --- 3) FaceID model (Recognition) ---
Write-Host "`n➡️  Flashing Face Recognition model @ 0x71040000..."
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -w "$RECBIN" 0x71040000 -v
if ($LASTEXITCODE -ne 0) { throw "FaceID model flash failed!" }

Start-Sleep -Seconds 1

# --- 4) Main firmware (.hex) ---
Write-Host "`n➡️  Flashing main firmware..."
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -hardRst -w "$APPHEX" -v
if ($LASTEXITCODE -ne 0) { throw "Application firmware flash failed!" }

# --- 5) Verification ---
Write-Host "`n➡️  Verifying detector and FaceID heads..."

STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71000000 16
STM32_Programmer_CLI -c port=SWD mode=UR -el "$env:DKEL" -r32 0x71040000 16

# --- 6) Full compare for FaceID ---
Write-Host "`n➡️  Reading back FaceID region for byte-compare..."
$size = (Get-Item "$RECBIN").Length
STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "$env:DKEL" -u 0x71040000 $size .\readback_faceid.bin
fc.exe /b .\readback_faceid.bin "$RECBIN"

Write-Host "`n✅ All flash operations completed successfully!"


