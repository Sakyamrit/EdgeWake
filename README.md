# EdgeWake

EdgeWake is a voice-activation project combining an ESP32 firmware prototype, TinyML keyword-spotting experiments, and a web dashboard. The firmware is intended to detect the wake phrase locally; the dashboard can display telemetry from a compatible WebSocket backend.

> **Project status:** Prototype. The dashboard, firmware, and model-training code are separate components; a compatible ASR/telemetry backend is not included in this repository.

## Repository contents

- `src/` — React and TypeScript dashboard.
- `Jarvis/` — PlatformIO/Arduino firmware for audio capture and on-device inference.
- `TinyML_Python/` — Python scripts, prepared features, datasets, and exported models for keyword spotting.
- `EdgeWake_PRD.md` — Product requirements and planned system architecture.

## Web dashboard

Requires Node.js and npm.

```bash
npm ci
```

Copy `.env.example` to `.env` and set `VITE_EDGEWAKE_WS_URL` to the WebSocket endpoint provided by your backend. The example endpoint is `ws://localhost:8000/ws/frontend`. Do not commit `.env` or put credentials in frontend environment variables.

Start the development server:

```bash
npm run dev
```

Check the TypeScript project and create a production build:

```bash
npm run lint
npm run build
```

The dashboard repository does not include the backend that serves the example WebSocket endpoint.

## ESP32 firmware

The PlatformIO project is in `Jarvis/`. Install PlatformIO Core or the PlatformIO IDE, connect a supported board, then run these commands from the repository root:

```bash
pio run -d Jarvis
pio run -d Jarvis -t upload
pio device monitor -d Jarvis
```

The current PlatformIO configuration selects the `esp32dev` board and Arduino framework. Firmware audio capture uses I2S pins defined in `Jarvis/src/main.cpp` (WS 15, SCK 14, SD 32); check your board and microphone wiring before powering the device. Serial output is configured for 115200 baud.

## TinyML workflow

The `TinyML_Python/` folder contains prepared `.npy` feature arrays and scripts for dataset preparation, splitting, training, evaluation, and INT8 conversion. The training scripts expect to be run with `TinyML_Python/` as the working directory.

Install Python dependencies appropriate to your environment, including NumPy and TensorFlow. The supplied data can be used to train and evaluate the model:

```bash
cd TinyML_Python
python train_model.py
python evaluate_model.py
python convert_int8.py
```

`convert_int8.py` expects the trained Keras model, training features, and normalization arrays in the current directory. The exported `wake_up_eddie_int8.tflite` model is included; the firmware uses the C++ model data in its own `Jarvis/src/` files. Re-run the dataset preparation and split scripts only when intentionally regenerating the prepared training data.
