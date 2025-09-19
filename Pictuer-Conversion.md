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