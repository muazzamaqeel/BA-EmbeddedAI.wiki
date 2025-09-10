
```powershell
stedgeai.exe generate `
  --model facenet_512_int_quant.tflite `
  --target stm32n6 `
  --st-neural-art default@C:\STM32_FaceRecognition\BA-EmbeddedAI\Model\FaceRecFiles\user_neuralart_STM32N6570-DK.json `
  --input-data-type uint8 `
  --output-data-type int8 `
  --name face_recognition `
  --no-inputs-allocation `
  --no-outputs-allocation `
  --workspace C:\STM32_FaceRecognition\BA-EmbeddedAI\Model\FaceRecFiles\st_ai_ws_faceid_0x71040000
```