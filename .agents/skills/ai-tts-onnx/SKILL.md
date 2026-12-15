---
name: ai-tts-onnx
description: >-
  Use this skill when modifying speech-to-text (faster-whisper), ONNX text-to-speech
  (Piper TTS), or the voice assistant pipeline in AssistantSystem and
  External/assistantHelper.py.
---

# Voice Assistant, Faster-Whisper STT & Piper ONNX TTS

MyHome's voice assistant combines [AssistantSystem.cs](file:///home/hristo/dev/MyHome/Systems/AssistantSystem.cs) (C# request matching, Jint execution, audio routing) with [External/assistantHelper.py](file:///home/hristo/dev/MyHome/External/assistantHelper.py) (Python STT/TTS subprocess).

## Architecture & File Locations

- **C# Controller & System**:
  - Endpoint: `POST /api/systems/Assistant/processRecord` in [SystemsController.cs](file:///home/hristo/dev/MyHome/Controllers/SystemsController.cs) receives uploaded audio bytes from `UI/pages/assistantPage.js` (`RecordRTC.js`) and calls `AssistantSystem.ProcessRecord(byte[])`.
  - Audio serving: `GET /api/songs/{fileName}` in [ApiController.cs](file:///home/hristo/dev/MyHome/Controllers/ApiController.cs) serves synthesized `.wav` buffers from `AssistantSystem.SpeakResponses` (cached for 1 minute) so `ISpeakerDriver.PlaySong("<hash>.wav")` can stream them to a room speaker.
  - Subprocess spawn: `AssistantSystem.Setup()` launches `python3 ../External/assistantHelper.py` with working directory `bin/` (`Models.Config.BinPath`).
- **Python Helper**: [External/assistantHelper.py](file:///home/hristo/dev/MyHome/External/assistantHelper.py)
  - Uses `faster_whisper.WhisperModel` (`WHISPER_MODEL = "./models/small-int8/"`, `WHISPER_LANGUAGE = "bg"`, `device="cpu"`, `compute_type="int8"`, `download_root="./models"`).
  - Uses `piper.PiperVoice.load(PIPER_MODEL, PIPER_MODEL + ".json")` with `onnxruntime` (`PIPER_MODEL = "./models/cs_CZ-jirka-medium.onnx"`).
  - Custom ONNX model assets in repo: `External/PiperModel/my_bg_model.onnx` and `External/PiperModel/my_bg_model.onnx.json`.
  - Note: relative `./models/...` paths in `assistantHelper.py` resolve from `bin/` when launched by `AssistantSystem`.

## Stdin/Stdout IPC Protocol

`AssistantSystem` guards subprocess access with `helperLock` (`Monitor.TryEnter(..., 10s)`):
- **`transcribe`**: sends `"transcribe\n"` followed by base64-encoded PCM16 audio; helper writes `base64(json([[start, end, text], ...]))` (note C# slices `result[2..(result.Length - 1)]` to strip Python's `b'...'` repr!).
- **`synthesize`**: sends `"synthesize\n"` followed by base64-encoded UTF-8 text; helper writes `base64(wav_bytes)` (again parsed from Python `b'...'` repr).
- **`exit`**: sent in `AssistantSystem.Stop()` to shut down cleanly.

## Request Processing Pipeline

1. `Transcribe(data)` returns text segments; joined text is passed to `ProcessRequest(request)`.
2. `RequestMapping` (`Dictionary<string, string>`, regex -> operation name) is matched against `request.ToLower().Trim()`.
3. Named regex capture groups are extracted and mapped through `ArgumentMapping`.
4. `ExecuteOperation(opName, args)` evaluates `Operations[opName]` in `MyHome.ExecuteJint` with `args` injected (stripping ` as <Type>` casts).
5. If `Speak` is true and a room `ISpeakerDriver` exists for `args["room"]`, `SpeakResponse()` synthesizes a WAV, stores it in `SpeakResponses`, and calls `speaker.PlaySong(...)`.

## Verification & Gotchas

- Preserve the Python `print(base64.b64encode(...))` (`b'...'`) + `sys.stdout.flush()` contract unless updating `AssistantSystem.cs` parsing (`result[2..(result.Length - 1)]`) in lockstep.
- Note in [External/assistantHelper.py](file:///home/hristo/dev/MyHome/External/assistantHelper.py): `transcribe(data)` currently reads the module-level `audio` variable (`np.frombuffer(audio, ...)`), and `models/` lives under `bin/models/` at runtime.
- Test Python syntax & imports: `python3 -m py_compile External/assistantHelper.py`
- Test C# build: `dotnet build MyHome.csproj`
