
```powershell
# convert_face_recognition_from_input_models.ps1
# Uses input_models\mobilefacenet_int8_faces.onnx
# Outputs everything into input_models\data\
# Weights are laid out for xSPI2 at 0x71040000

$ErrorActionPreference = 'Stop'

# --- paths (edit ROOT / STEDGEAI if needed) ---
$ROOT     = 'C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main'
$STEDGEAI = 'C:\ST\STEdgeAI\2.2\Utilities\windows\stedgeai.exe'
$MODEL    = Join-Path $ROOT 'input_models\mobilefacenet_int8_faces.onnx'
$OUT      = Join-Path $ROOT 'input_models\data'   # <- outputs land here
$ADDR     = '0x71040000'                          # target address in xSPI2

# Your same options + the required --fake-Qmn
$OPTS = '-O0 --all-buffers-info --mvei --cache-maintenance --Oalt-sched --enable-virtual-mem-pools --Omax-ca-pipe 4 --Ocache-opt --Os --enable-epoch-controller --fake-Qmn'

# --- checks & layout ---
if (!(Test-Path $STEDGEAI)) { throw "stedgeai.exe not found: $STEDGEAI" }
if (!(Test-Path $MODEL))    { throw "Model not found: $MODEL" }
New-Item -ItemType Directory -Force -Path $OUT | Out-Null
$ws = Join-Path $OUT 'st_ai_ws'
New-Item -ItemType Directory -Force -Path $ws | Out-Null

# --- memory pool (.mpool) with xSPI2 offset = $ADDR ---
$mpoolPath = Join-Path $OUT 'face_recognition.mpool'
@"
{ "params":{"param":[{"paramname":"max_onchip_sram_size","value":"1024","magnitude":"KBYTES"}]},
  "memory":{"cacheinfo":[{"nlines":512,"linesize":64,"associativity":8,"bypass_enable":1,
  "prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":13.584,"write_power":12.645}}],"mem_file_prefix":"atonbuf",
  "mempools":[
    {"fname":"AXIFLEXMEM","name":"flexMEM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":9.381,"write_power":8.569},"offset":{"value":"0x34000000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM1","name":"cpuRAM1","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":16.616,"write_power":14.522},"offset":{"value":"0x34080000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM2","name":"cpuRAM2","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":17.324,"write_power":15.321},"offset":{"value":"0x34100000","magnitude":"BYTES"},"size":{"value":"1024","magnitude":"KBYTES"}},
    {"fname":"AXISRAM3","name":"npuRAM3","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34200000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM4","name":"npuRAM4","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34270000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM5","name":"npuRAM5","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x342e0000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM6","name":"npuRAM6","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":19.006,"write_power":15.790},"offset":{"value":"0x34350000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"xSPI1","name":"hyperRAM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"HIGH","byteWidth":2,"freqRatio":5.00,"cacheable":"CACHEABLE_ON","read_power":380,"write_power":340.0,"constants_preferred":"true"},"offset":{"value":"0x90000000","magnitude":"BYTES"},"size":{"value":"16","magnitude":"MBYTES"}},
    {"fname":"xSPI2","name":"octoFlash","fformat":"FORMAT_RAW","prop":{"rights":"ACC_READ","throughput":"MID","latency":"HIGH","byteWidth":1,"freqRatio":6.00,"cacheable":"CACHEABLE_ON","read_power":110,"write_power":400.0,"constants_preferred":"true"},"offset":{"value":"$ADDR","magnitude":"BYTES"},"size":{"value":"61","magnitude":"MBYTES"}}
  ]}}
"@ | Set-Content -Path $mpoolPath -Encoding ascii

# --- neural-art profile that points to the mpool and includes the options ---
$stnaPath = Join-Path $OUT 'face_recognition_stna.json'
@{ Globals=@{}; Profiles=@{ face_recognition=@{ memory_pool=$mpoolPath; options=$OPTS }}} |
  ConvertTo-Json -Depth 5 | Set-Content -Path $stnaPath -Encoding ascii

# Quick sanity: must print True (ensures --fake-Qmn is present)
((Get-Content $stnaPath) -match 'fake-Qmn') | Out-Null

# --- run the conversion ---
& $STEDGEAI generate `
  --name face_recognition `
  --model $MODEL `
  --target stm32n6 `
  --st-neural-art ("face_recognition@" + $stnaPath) `
  --input-data-type float32 `
  --workspace $ws `
  --output $OUT

# --- collect results into input_models\data ---
$codeDir = Join-Path $OUT 'code'
New-Item -ItemType Directory -Force -Path $codeDir | Out-Null
Get-ChildItem -Path $OUT -File -Include 'face_recognition*.c','face_recognition*.h','face_recognition*_ecblobs.h' |
  Copy-Item -Destination $codeDir -Force

# Preferred RAW name
$raw = Get-ChildItem -Path $OUT -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' | Select-Object -First 1
if ($raw) {
  $rawOut = Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw'
  Copy-Item $raw.FullName $rawOut -Force
  Write-Host "`n[OK] RAW weights: $rawOut"

  # Optional: also make an Intel HEX at the correct base address (if objcopy is in PATH)
  if (Get-Command arm-none-eabi-objcopy -ErrorAction SilentlyContinue) {
    $hexOut = Join-Path $OUT 'face_recognition_data.hex'
    & arm-none-eabi-objcopy -I binary $rawOut --change-addresses=$ADDR -O ihex $hexOut
    Write-Host "[OK] HEX created: $hexOut"
  }
} else {
  Write-Warning "Could not find the RAW weights automatically. Check $ws\neural_art__face_recognition"
}

Write-Host "`nDONE."
Write-Host "Code + headers: $codeDir"
Write-Host "Workspace:      $ws"
Write-Host "Flash RAW @ $ADDR (example):"
Write-Host '  STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr" -w ' (Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw') $ADDR ' -v'
```




# Attempt 2
```powershell

# convert_face_recognition_from_input_models.ps1
# ONNX -> STM32N6 (FaceRec) conversion using ST Edge AI 2.2 (no --io-config)
# Outputs to input_models\data\ and places weights for xSPI2 @ 0x71040000

$ErrorActionPreference = 'Stop'

# --- paths (edit ROOT / STEDGEAI if needed) ---
$ROOT     = 'C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main'
$STEDGEAI = 'C:\ST\STEdgeAI\2.2\Utilities\windows\stedgeai.exe'
$MODEL    = Join-Path $ROOT 'input_models\mobilefacenet_int8_faces.onnx'
$OUT      = Join-Path $ROOT 'input_models\data'            # outputs land here
$ws       = Join-Path $OUT  'st_ai_ws'
$ADDR     = '0x71040000'                                   # target address in xSPI2

# Your options + required --fake-Qmn
$OPTS = '-O0 --all-buffers-info --mvei --cache-maintenance --Oalt-sched --enable-virtual-mem-pools --Omax-ca-pipe 4 --Ocache-opt --Os --enable-epoch-controller --fake-Qmn'

# --- checks & layout ---
if (!(Test-Path $STEDGEAI)) { throw "stedgeai.exe not found: $STEDGEAI" }
if (!(Test-Path $MODEL))    { throw "Model not found: $MODEL" }
New-Item -ItemType Directory -Force -Path $OUT | Out-Null
New-Item -ItemType Directory -Force -Path $ws  | Out-Null

# --- memory pool (.mpool) with xSPI2 base address ---
$mpoolPath = Join-Path $OUT 'face_recognition.mpool'
@"
{ "params":{"param":[{"paramname":"max_onchip_sram_size","value":"1024","magnitude":"KBYTES"}]},
  "memory":{"cacheinfo":[{"nlines":512,"linesize":64,"associativity":8,"bypass_enable":1,
  "prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":13.584,"write_power":12.645}}],"mem_file_prefix":"atonbuf",
  "mempools":[
    {"fname":"AXIFLEXMEM","name":"flexMEM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":9.381,"write_power":8.569},"offset":{"value":"0x34000000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM1","name":"cpuRAM1","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":16.616,"write_power":14.522},"offset":{"value":"0x34080000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM2","name":"cpuRAM2","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":17.324,"write_power":15.321},"offset":{"value":"0x34100000","magnitude":"BYTES"},"size":{"value":"1024","magnitude":"KBYTES"}},
    {"fname":"AXISRAM3","name":"npuRAM3","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34200000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM4","name":"npuRAM4","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34270000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM5","name":"npuRAM5","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x342e0000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM6","name":"npuRAM6","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":19.006,"write_power":15.790},"offset":{"value":"0x34350000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"xSPI1","name":"hyperRAM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"HIGH","byteWidth":2,"freqRatio":5.00,"cacheable":"CACHEABLE_ON","read_power":380,"write_power":340.0,"constants_preferred":"true"},"offset":{"value":"0x90000000","magnitude":"BYTES"},"size":{"value":"16","magnitude":"MBYTES"}},
    {"fname":"xSPI2","name":"octoFlash","fformat":"FORMAT_RAW","prop":{"rights":"ACC_READ","throughput":"MID","latency":"HIGH","byteWidth":1,"freqRatio":6.00,"cacheable":"CACHEABLE_ON","read_power":110,"write_power":400.0,"constants_preferred":"true"},"offset":{"value":"$ADDR","magnitude":"BYTES"},"size":{"value":"61","magnitude":"MBYTES"}}
  ]}}
"@ | Set-Content -Path $mpoolPath -Encoding ascii

# --- neural-art profile using the mpool + options ---
$stnaPath = Join-Path $OUT 'face_recognition_stna.json'
@{ Globals=@{}; Profiles=@{ face_recognition=@{ memory_pool=$mpoolPath; options=$OPTS }}} |
  ConvertTo-Json -Depth 5 | Set-Content -Path $stnaPath -Encoding ascii

# Sanity: ensure --fake-Qmn present
if (-not ((Get-Content $stnaPath) -match 'fake-Qmn')) { throw "stna profile missing --fake-Qmn" }

Write-Host "`n[1/3] Running STEdgeAI conversion..." -ForegroundColor Cyan
& $STEDGEAI generate `
  --name face_recognition `
  --model $MODEL `
  --target stm32n6 `
  --st-neural-art ("face_recognition@" + $stnaPath) `
  --input-data-type float32 `
  --workspace $ws `
  --output $OUT
if ($LASTEXITCODE -ne 0) { throw "STEdgeAI generate failed with code $LASTEXITCODE" }

Write-Host "[2/3] Collecting code/headers..." -ForegroundColor Cyan
$codeDir = Join-Path $OUT 'code'
New-Item -ItemType Directory -Force -Path $codeDir | Out-Null
Get-ChildItem -Path $OUT -File -Include 'face_recognition*.c','face_recognition*.h','face_recognition*_ecblobs.h' |
  Copy-Item -Destination $codeDir -Force

Write-Host "[3/3] Resolving RAW weights location..." -ForegroundColor Cyan
# The tool usually emits exactly this filename in $OUT:
$rawOut = Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw'
$rawSrc = $null

if (Test-Path $rawOut) {
  # If that file already exists AND is non-empty, do nothing.
  $len = (Get-Item $rawOut).Length
  if ($len -gt 0) {
    Write-Host "[OK] RAW weights found at target path: $rawOut ($len bytes)" -ForegroundColor Green
  } else {
    Write-Warning "RAW at target path is empty (0 bytes): $rawOut — searching workspace for a valid source..."
    $rawSrc = Get-ChildItem -Path $ws -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue |
              Sort-Object Length -Descending | Select-Object -First 1
  }
} else {
  # Not present at expected path; try to locate the largest RAW in workspace/out
  $rawSrc = @( Get-ChildItem -Path $OUT -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue;
               Get-ChildItem -Path $ws  -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue ) |
            Sort-Object Length -Descending | Select-Object -First 1
}

if ($rawSrc) {
  if ($rawSrc.FullName -ieq $rawOut) {
    # Source already is the target — DO NOT COPY onto itself (would truncate on some systems).
    $len = (Get-Item $rawOut).Length
    if ($len -le 0) { throw "Found RAW at $rawOut but it is 0 bytes. Conversion likely failed." }
  } else {
    Copy-Item $rawSrc.FullName $rawOut -Force
  }
}

# Final guard: RAW must exist and be non-zero
if (!(Test-Path $rawOut)) { throw "RAW weights not found." }
$finalLen = (Get-Item $rawOut).Length
if ($finalLen -le 0) { throw "RAW weights are empty at $rawOut. Check conversion logs." }

Write-Host "[OK] RAW weights ready: $rawOut ($finalLen bytes)" -ForegroundColor Green

# Optional: emit a HEX at the proper base address if objcopy is available
if (Get-Command arm-none-eabi-objcopy -ErrorAction SilentlyContinue) {
  $hexOut = Join-Path $OUT 'face_recognition_data.hex'
  & arm-none-eabi-objcopy -I binary $rawOut --change-addresses=$ADDR -O ihex $hexOut
  if ($LASTEXITCODE -ne 0 -or -not (Test-Path $hexOut)) { throw "objcopy failed creating HEX." }
  Write-Host "[OK] HEX created: $hexOut"
} else {
  Write-Host "(objcopy not found — skipping HEX generation)"
}

Write-Host "`nDONE."
Write-Host "Code + headers: $codeDir"
Write-Host "Workspace:      $ws"
Write-Host "RAW weights:    $rawOut"
Write-Host "Flash RAW @ $ADDR (example):"
Write-Host '  STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr" -w ' (Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw') $ADDR ' -v'
```
##Verfication 
```powershell
(Get-Item "C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main\input_models\data\face_recognition_atonbuf.xSPI2.raw").Length
```

# Attempt 3
```powershell
# convert_face_recognition_from_input_models.ps1
# ONNX -> STM32N6 (FaceRec) with ST Edge AI 2.2 (no io-config in this version)

$ErrorActionPreference = 'Stop'

$ROOT     = 'C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main'
$STEDGEAI = 'C:\ST\STEdgeAI\2.2\Utilities\windows\stedgeai.exe'
$MODEL    = Join-Path $ROOT 'input_models\mobilefacenet_int8_faces.onnx'
$OUT      = Join-Path $ROOT 'input_models\data'
$ws       = Join-Path $OUT  'st_ai_ws'
$ADDR     = '0x71040000'

# No io-config here; keep options compatible with 2.2
$OPTS = '-O0 --all-buffers-info --mvei --cache-maintenance --Oalt-sched --enable-virtual-mem-pools --Omax-ca-pipe 4 --Ocache-opt --Os --enable-epoch-controller --fake-Qmn'

if (!(Test-Path $STEDGEAI)) { throw "stedgeai.exe not found: $STEDGEAI" }
if (!(Test-Path $MODEL))    { throw "Model not found: $MODEL" }
New-Item -ItemType Directory -Force -Path $OUT | Out-Null
New-Item -ItemType Directory -Force -Path $ws  | Out-Null

# Memory pool at xSPI2 base
$mpoolPath = Join-Path $OUT 'face_recognition.mpool'
@"
{ "params":{"param":[{"paramname":"max_onchip_sram_size","value":"1024","magnitude":"KBYTES"}]},
  "memory":{"cacheinfo":[{"nlines":512,"linesize":64,"associativity":8,"bypass_enable":1,
  "prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":13.584,"write_power":12.645}}],"mem_file_prefix":"atonbuf",
  "mempools":[
    {"fname":"AXIFLEXMEM","name":"flexMEM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":9.381,"write_power":8.569},"offset":{"value":"0x34000000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM1","name":"cpuRAM1","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":16.616,"write_power":14.522},"offset":{"value":"0x34080000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM2","name":"cpuRAM2","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":17.324,"write_power":15.321},"offset":{"value":"0x34100000","magnitude":"BYTES"},"size":{"value":"1024","magnitude":"KBYTES"}},
    {"fname":"AXISRAM3","name":"npuRAM3","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34200000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM4","name":"npuRAM4","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34270000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM5","name":"npuRAM5","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x342e0000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM6","name":"npuRAM6","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":19.006,"write_power":15.790},"offset":{"value":"0x34350000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"xSPI1","name":"hyperRAM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"HIGH","byteWidth":2,"freqRatio":5.00,"cacheable":"CACHEABLE_ON","read_power":380,"write_power":340.0,"constants_preferred":"true"},"offset":{"value":"0x90000000","magnitude":"BYTES"},"size":{"value":"16","magnitude":"MBYTES"}},
    {"fname":"xSPI2","name":"octoFlash","fformat":"FORMAT_RAW","prop":{"rights":"ACC_READ","throughput":"MID","latency":"HIGH","byteWidth":1,"freqRatio":6.00,"cacheable":"CACHEABLE_ON","read_power":110,"write_power":400.0,"constants_preferred":"true"},"offset":{"value":"$ADDR","magnitude":"BYTES"},"size":{"value":"61","magnitude":"MBYTES"}}
  ]}}
"@ | Set-Content -Path $mpoolPath -Encoding ascii

$stnaPath = Join-Path $OUT 'face_recognition_stna.json'
@{ Globals=@{}; Profiles=@{ face_recognition=@{ memory_pool=$mpoolPath; options=$OPTS }}} |
  ConvertTo-Json -Depth 5 | Set-Content -Path $stnaPath -Encoding ascii
if (-not ((Get-Content $stnaPath) -match 'fake-Qmn')) { throw "stna profile missing --fake-Qmn" }

Write-Host "`n[1/3] Running STEdgeAI conversion..." -ForegroundColor Cyan
& $STEDGEAI generate `
  --name face_recognition `
  --model $MODEL `
  --target stm32n6 `
  --st-neural-art ("face_recognition@" + $stnaPath) `
  --input-data-type float32 `
  --output-data-type float32 `
  --workspace $ws `
  --output $OUT
if ($LASTEXITCODE -ne 0) { throw "STEdgeAI generate failed with code $LASTEXITCODE" }

Write-Host "[2/3] Collecting code/headers..." -ForegroundColor Cyan
$codeDir = Join-Path $OUT 'code'
New-Item -ItemType Directory -Force -Path $codeDir | Out-Null
Get-ChildItem -Path $OUT -File -Include 'face_recognition*.c','face_recognition*.h','face_recognition*_ecblobs.h' |
  Copy-Item -Destination $codeDir -Force

Write-Host "[3/3] Resolving RAW weights location..." -ForegroundColor Cyan
$rawOut = Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw'
$rawSrc = $null
if (Test-Path $rawOut) {
  $len = (Get-Item $rawOut).Length
  if ($len -le 0) {
    Write-Warning "RAW at target path is empty – searching..."
    $rawSrc = Get-ChildItem -Path $ws -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue |
              Sort-Object Length -Descending | Select-Object -First 1
  }
} else {
  $rawSrc = @( Get-ChildItem -Path $OUT -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue;
               Get-ChildItem -Path $ws  -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue ) |
            Sort-Object Length -Descending | Select-Object -First 1
}
if ($rawSrc) { if ($rawSrc.FullName -ine $rawOut) { Copy-Item $rawSrc.FullName $rawOut -Force } }
if (!(Test-Path $rawOut)) { throw "RAW weights not found." }
$finalLen = (Get-Item $rawOut).Length
if ($finalLen -le 0) { throw "RAW weights are empty at $rawOut." }
Write-Host "[OK] RAW weights ready: $rawOut ($finalLen bytes)" -ForegroundColor Green

if (Get-Command arm-none-eabi-objcopy -ErrorAction SilentlyContinue) {
  $hexOut = Join-Path $OUT 'face_recognition_data.hex'
  & arm-none-eabi-objcopy -I binary $rawOut --change-addresses=$ADDR -O ihex $hexOut
  if ($LASTEXITCODE -ne 0 -or -not (Test-Path $hexOut)) { throw "objcopy failed creating HEX." }
  Write-Host "[OK] HEX created: $hexOut"
} else {
  Write-Host "(objcopy not found — skipping HEX generation)"
}

Write-Host "`nDONE."
Write-Host "Code + headers: $codeDir"
Write-Host "Workspace:      $ws"
Write-Host "RAW weights:    $rawOut"
Write-Host "Flash RAW @ $ADDR (example):"
Write-Host '  STM32_Programmer_CLI -c port=SWD mode=HOTPLUG -el "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\ExternalLoader\MX66UW1G45G_STM32N6570-DK.stldr" -w ' (Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw') $ADDR ' -v'
```


# Attempt 4
```powershell

# convert_face_recognition_from_input_models.ps1
# ONNX -> STM32N6 (FaceRec) using ST Edge AI 2.2 (no io-config; uses --fake-Qmn)
# Face Recognition blob goes to xSPI2 @ 0x71040000 (as required)

$ErrorActionPreference = 'Stop'

# --- paths ---
$ROOT     = 'C:\Programming\STM32N6-FaceRecognition-main\STM32N6-FaceRecognition-main'
$STEDGEAI = 'C:\ST\STEdgeAI\2.2\Utilities\windows\stedgeai.exe'
$MODEL    = Join-Path $ROOT 'input_models\mobilefacenet_int8_faces.onnx'
$OUT      = Join-Path $ROOT 'input_models\data'
$ws       = Join-Path $OUT  'st_ai_ws'

# --- target address for Face Recognition ---
$ADDR           = '0x71040000'            # REQUIRED base for FaceID in your layout
$ADDR_DEC       = [Convert]::ToUInt32($ADDR,16)
$SAFE_TOP_DEC   = [Convert]::ToUInt32('0x72000000',16)  # just a guard to avoid spilling into the next region

# --- options (OK with v2.2) ---
$OPTS = '-O0 --all-buffers-info --mvei --cache-maintenance --Oalt-sched --enable-virtual-mem-pools --Omax-ca-pipe 4 --Ocache-opt --Os --enable-epoch-controller --fake-Qmn'

# --- checks & dirs ---
if (!(Test-Path $STEDGEAI)) { throw "stedgeai.exe not found: $STEDGEAI" }
if (!(Test-Path $MODEL))    { throw "Model not found: $MODEL" }
New-Item -ItemType Directory -Force -Path $OUT | Out-Null
New-Item -ItemType Directory -Force -Path $ws  | Out-Null

# --- memory pool (.mpool) pinned at xSPI2 $ADDR ---
$mpoolPath = Join-Path $OUT 'face_recognition.mpool'
@"
{ "params":{"param":[{"paramname":"max_onchip_sram_size","value":"1024","magnitude":"KBYTES"}]},
  "memory":{"cacheinfo":[{"nlines":512,"linesize":64,"associativity":8,"bypass_enable":1,
  "prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":13.584,"write_power":12.645}}],"mem_file_prefix":"atonbuf",
  "mempools":[
    {"fname":"AXIFLEXMEM","name":"flexMEM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":9.381,"write_power":8.569},"offset":{"value":"0x34000000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM1","name":"cpuRAM1","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":16.616,"write_power":14.522},"offset":{"value":"0x34080000","magnitude":"BYTES"},"size":{"value":"0","magnitude":"KBYTES"}},
    {"fname":"AXISRAM2","name":"cpuRAM2","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"MID","byteWidth":8,"freqRatio":2.50,"read_power":17.324,"write_power":15.321},"offset":{"value":"0x34100000","magnitude":"BYTES"},"size":{"value":"1024","magnitude":"KBYTES"}},
    {"fname":"AXISRAM3","name":"npuRAM3","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34200000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM4","name":"npuRAM4","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x34270000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM5","name":"npuRAM5","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":18.531,"write_power":16.201},"offset":{"value":"0x342e0000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"AXISRAM6","name":"npuRAM6","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"HIGH","latency":"LOW","byteWidth":8,"freqRatio":1.25,"read_power":19.006,"write_power":15.790},"offset":{"value":"0x34350000","magnitude":"BYTES"},"size":{"value":"448","magnitude":"KBYTES"}},
    {"fname":"xSPI1","name":"hyperRAM","fformat":"FORMAT_RAW","prop":{"rights":"ACC_WRITE","throughput":"MID","latency":"HIGH","byteWidth":2,"freqRatio":5.00,"cacheable":"CACHEABLE_ON","read_power":380,"write_power":340.0,"constants_preferred":"true"},"offset":{"value":"0x90000000","magnitude":"BYTES"},"size":{"value":"16","magnitude":"MBYTES"}},
    {"fname":"xSPI2","name":"octoFlash","fformat":"FORMAT_RAW","prop":{"rights":"ACC_READ","throughput":"MID","latency":"HIGH","byteWidth":1,"freqRatio":6.00,"cacheable":"CACHEABLE_ON","read_power":110,"write_power":400.0,"constants_preferred":"true"},"offset":{"value":"$ADDR","magnitude":"BYTES"},"size":{"value":"61","magnitude":"MBYTES"}}
  ]}}
"@ | Set-Content -Path $mpoolPath -Encoding ascii

# --- st-neural-art profile ---
$stnaPath = Join-Path $OUT 'face_recognition_stna.json'
@{ Globals=@{}; Profiles=@{ face_recognition=@{ memory_pool=$mpoolPath; options=$OPTS }}} |
  ConvertTo-Json -Depth 5 | Set-Content -Path $stnaPath -Encoding ascii
if (-not ((Get-Content $stnaPath) -match 'fake-Qmn')) { throw "stna profile missing --fake-Qmn" }

# --- 1) Generate ---
Write-Host "`n[1/5] Running STEdgeAI conversion..." -ForegroundColor Cyan
& $STEDGEAI generate `
  --name face_recognition `
  --model $MODEL `
  --target stm32n6 `
  --st-neural-art ("face_recognition@" + $stnaPath) `
  --input-data-type float32 `
  --output-data-type float32 `
  --workspace $ws `
  --output $OUT
if ($LASTEXITCODE -ne 0) { throw "STEdgeAI generate failed with code $LASTEXITCODE" }

# --- 2) Collect code/headers ---
Write-Host "[2/5] Collecting code/headers..." -ForegroundColor Cyan
$codeDir = Join-Path $OUT 'code'
New-Item -ItemType Directory -Force -Path $codeDir | Out-Null
Get-ChildItem -Path $OUT -File -Include 'face_recognition*.c','face_recognition*.h','face_recognition*_ecblobs.h' |
  Copy-Item -Destination $codeDir -Force

# --- 3) Resolve RAW, emit BIN & HEX at $ADDR ---
Write-Host "[3/5] Resolving RAW & emitting BIN/HEX @ $ADDR ..." -ForegroundColor Cyan
$rawOut = Join-Path $OUT 'face_recognition_atonbuf.xSPI2.raw'
$rawSrc = $null
if (Test-Path $rawOut) {
  $len = (Get-Item $rawOut).Length
  if ($len -le 0) {
    $rawSrc = Get-ChildItem -Path $ws -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue | Sort-Object Length -Descending | Select-Object -First 1
  }
} else {
  $rawSrc = @( Get-ChildItem -Path $OUT -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue;
               Get-ChildItem -Path $ws  -Recurse -File -Include '*atonbuf*.raw','face_recognition*.raw' -ErrorAction SilentlyContinue ) | Sort-Object Length -Descending | Select-Object -First 1
}
if ($rawSrc) { if ($rawSrc.FullName -ine $rawOut) { Copy-Item $rawSrc.FullName $rawOut -Force } }
if (!(Test-Path $rawOut)) { throw "RAW weights not found." }
$finalLen = (Get-Item $rawOut).Length
if ($finalLen -le 0) { throw "RAW weights are empty at $rawOut." }
Write-Host "[OK] RAW ready: $rawOut ($finalLen bytes)" -ForegroundColor Green

# emit BIN (identical bytes; convenient for your flash script)
$binOut = Join-Path $OUT 'face_recognition_atonbuf.xSPI2.bin'
Copy-Item $rawOut $binOut -Force

# guard: ensure [ADDR, ADDR+size) does not cross 0x72000000 (sanity only)
$endDec = $ADDR_DEC + $finalLen
if ($endDec -gt $SAFE_TOP_DEC) {
  throw ("FaceRec blob size {0} bytes overflows past 0x72000000 when placed at {1}" -f $finalLen, $ADDR)
}

# emit HEX (at $ADDR) if objcopy exists
$hexOut = Join-Path $OUT 'face_recognition_data.hex'
if (Get-Command arm-none-eabi-objcopy -ErrorAction SilentlyContinue) {
  & arm-none-eabi-objcopy -I binary $rawOut --change-addresses=$ADDR -O ihex $hexOut
  if ($LASTEXITCODE -ne 0 -or -not (Test-Path $hexOut)) { throw "objcopy failed creating HEX." }
  Write-Host "[OK] HEX created: $hexOut"
} else {
  Write-Host "(objcopy not found — skipping HEX generation)"
}

# --- 4) Dump I/O tensor info (sanity for WRONG_INDEX issues) ---
Write-Host "[4/5] Dump I/O tensors (sanity)..." -ForegroundColor Cyan
$bufInfo = Get-ChildItem -Path $OUT -Recurse -Filter '*buffers*info*.json' | Select-Object -First 1
if ($bufInfo) {
  $j = Get-Content $bufInfo.FullName | ConvertFrom-Json
  Write-Host "Inputs:" -ForegroundColor Yellow
  if ($j.inputs) { $j.inputs | ForEach-Object { "{0}  idx={1}  dtype={2}  shape={3}" -f $_.name, $_.index, $_.dtype, ($_.shape -join 'x') } | Write-Host }
  Write-Host "Outputs:" -ForegroundColor Yellow
  if ($j.outputs) { $j.outputs | ForEach-Object { "{0}  idx={1}  dtype={2}  shape={3}" -f $_.name, $_.index, $_.dtype, ($_.shape -join 'x') } | Write-Host }
} else {
  Write-Host "(no *buffers*info*.json found; ok if tool version doesn’t emit it)"
}

# --- 5) Print verification hints ---
Write-Host "[5/5] Verification hints (same terminal):" -ForegroundColor Cyan
Write-Host ("  arm-none-eabi-objdump -h `"{0}`" | findstr 7104" -f $hexOut)
Write-Host ("  # expect addresses at/near {0}" -f $ADDR)
Write-Host ""
Write-Host "DONE."
Write-Host ("Code + headers: {0}" -f $codeDir)
Write-Host ("Workspace:      {0}" -f $ws)
Write-Host ("RAW weights:    {0}" -f $rawOut)
Write-Host ("BIN weights:    {0}" -f $binOut)
Write-Host ("HEX (if made):  {0}" -f $hexOut)
```