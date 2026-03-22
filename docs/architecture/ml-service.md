# ML Service Architecture

VoiceBook integrates with Yandex Cloud AI services for speech recognition and natural language processing. This document describes the ML pipeline, service integration, and processing logic.

---

## Overview

The ML service layer is implemented within the FastAPI backend and consists of three main components:

| Component | Service | Purpose |
|-----------|---------|---------|
| Audio Processing | FFmpeg | Convert WAV to OGG Opus format |
| Speech-to-Text | Yandex STT (SpeechKit) | Transcribe audio to text |
| Text Analysis | Yandex GPT | Emotion detection, insights, summarization |

---

## Audio Processing Pipeline

```mermaid
graph TB
    A[User Uploads WAV/MP3] --> B[Validate File]
    B --> C{File Format?}
    
    C -->|WAV| D[Convert to OGG Opus]
    C -->|OGG| E[Validate OGG Opus]
    C -->|Other| F[Reject - Unsupported]
    
    D --> G[Upload to Object Storage]
    E --> G
    
    G --> H[Request STT Transcription]
    H --> I[Poll for Completion]
    I --> J[Receive Transcript]
    
    J --> K[Send to GPT - Insight Prompt]
    J --> L[Send to GPT - Summary Prompt]
    
    K --> M[Parse Emotion + Insights]
    L --> N[Parse Summary]
    
    M --> O[Store in Database]
    N --> O
```

---

## Audio Processor Service

The `AudioProcessor` class handles the complete audio processing workflow.

### Class Structure

```python
class AudioProcessor:
    def __init__(self):
        self.summary_prompt = "..."      # Prompt for text summarization
        self.insight_prompt = "..."      # Prompt for emotion analysis
    
    def process_audio(self, audio_path: str) -> Dict[str, Any]:
        """Main entry point for audio processing"""
        # 1. Convert audio to OGG Opus
        # 2. Upload to Object Storage
        # 3. Transcribe via STT
        # 4. Analyze via GPT
        # 5. Return results
    
    def wav_to_ogg_opus(self, input_path: str, output_path: str):
        """Convert WAV to OGG Opus using FFmpeg"""
    
    def is_valid_ogg_opus(self, path: str) -> bool:
        """Validate OGG Opus file format"""
```

### Audio Conversion

When a WAV file is uploaded, it is converted to OGG Opus format for STT compatibility:

```python
def wav_to_ogg_opus(input_path: str, output_path: str):
    cmd = [
        "ffmpeg", "-y",
        "-i", input_path,
        "-c:a", "libopus",
        "-b:a", "64k",
        "-application", "voip",
        "-frame_duration", "60",
        output_path
    ]
    subprocess.run(cmd, check=True)
```

**Parameters:**

- `-c:a libopus` — Opus codec
- `-b:a 64k` — Bitrate (balanced between quality and file size)
- `-application voip` — Optimized for voice
- `-frame_duration 60` — 60ms frames for speech

---

## Yandex STT Integration

### Service Endpoints

| Endpoint | Purpose |
|----------|---------|
| `https://storage.yandexcloud.net` | Object Storage upload |
| `https://transcribe.api.cloud.yandex.net/speech/stt/v2/longRunningRecognize` | Start transcription |
| `https://operation.api.cloud.yandex.net/operations/{id}` | Poll for results |

### Upload to Object Storage

```python
def upload_to_bucket(local_file_path: str) -> str:
    s3 = boto3.client(
        "s3",
        endpoint_url="https://storage.yandexcloud.net",
        aws_access_key_id=settings.SECRET_KEY_ID,
        aws_secret_access_key=settings.SECRET_KEY,
        config=Config(signature_version="s3v4")
    )
    
    object_name = f"stt/{datetime.now().strftime('%m-%d_%H:%M:%S')}_{uuid.uuid4().hex}.ogg"
    s3.upload_file(local_file_path, settings.BUCKET_NAME, object_name)
    
    return f"storage.yandexcloud.net/{settings.BUCKET_NAME}/{object_name}"
```

### Start Transcription

```python
def start_transcription(iam_token: str, audio_uri: str) -> str:
    payload = {
        "config": {
            "specification": {
                "languageCode": "ru-RU",
                "model": "general",
                "profanityFilter": False,
                "literatureText": True,
                "audioEncoding": "OGG_OPUS"
            }
        },
        "audio": {"uri": f"https://{audio_uri}"}
    }
    
    headers = {"Authorization": f"Bearer {iam_token}"}
    resp = requests.post(STT_URL, headers=headers, json=payload)
    return resp.json()["id"]
```

### Poll for Results

```python
def get_transcription_result(iam_token: str, operation_id: str) -> str:
    url = f"{OPERATION_URL}/{operation_id}"
    
    while True:
        resp = requests.get(url, headers={"Authorization": f"Bearer {iam_token}"})
        data = resp.json()
        
        if data.get("done"):
            chunks = data["response"].get("chunks", [])
            text_parts = [ch["alternatives"][0]["text"] for ch in chunks if ch.get("alternatives")]
            return " ".join(text_parts)
        
        time.sleep(5)
```

---

## Yandex GPT Integration

### Service Endpoint

```
https://llm.api.cloud.yandex.net/foundationModels/v1/completion
```

### Prompt Structure

Two specialized prompts are used for different purposes:

#### Insight Prompt (Model: yandexgpt)

```python
self.insight_prompt = """
Ты — внимательный и заботливый психолог. Твоя задача — проанализировать предоставленный текст и дать обратную связь, как если бы ты разговаривал с клиентом на сессии. Обращайся к автору текста на "ты".

Проанализируй текст и представь результат в формате JSON по указанной ниже структуре.

{
  "emotion": "",
  "insights": {
    "emotional_dynamics": "",
    "key_triggers": [],
    "physical_reaction": "",
    "coping_strategies": {
      "effective": "",
      "ineffective": ""
    },
    "support": "",
    "recommendations": []
  }
}

В поле emotion укажи одну из эмоций: angry, disgust, fearful, happy, neutral, sadness, surprised.
"""
```

**Output Example:**
```json
{
  "emotion": "happy",
  "insights": {
    "emotional_dynamics": "The user starts with a neutral tone and becomes increasingly enthusiastic when discussing project completion.",
    "key_triggers": ["project completion", "successful integration"],
    "physical_reaction": "",
    "coping_strategies": {
      "effective": "Celebrating small wins",
      "ineffective": ""
    },
    "support": "You've clearly put a lot of effort into this project.",
    "recommendations": [
      "Continue documenting your progress",
      "Share your achievements with supportive peers"
    ]
  }
}
```

#### Summary Prompt (Model: yandexgpt-lite)

```python
self.summary_prompt = """
Сделай краткое и точное саммари текста простым человеческим языком. Обращайся к автору текста на "ты". Перескажи содержание и выдели главный эмоциональный посыл так, как будто ты его понимаешь и принимаешь.
"""
```

**Output Example:**
```
"Сегодня вы поделились радостью от завершения важного проекта. Вы чувствуете гордость за свою работу и облегчение после долгих усилий."
```

---

## GPT Request Function

```python
def call_gpt(text: str, prompt: str, model_name: str, iam_token: str) -> str:
    headers = {
        "Authorization": f"Bearer {iam_token}",
        "Content-Type": "application/json"
    }
    
    data = {
        "modelUri": f"gpt://{settings.FOLDER_ID}/{model_name}",
        "completionOptions": {
            "stream": False,
            "temperature": 0.3,
            "maxTokens": 500
        },
        "messages": [
            {"role": "system", "text": prompt},
            {"role": "user", "text": text}
        ]
    }
    
    resp = requests.post(GPT_URL, headers=headers, json=data, timeout=30)
    response_text = resp.json()["result"]["alternatives"][0]["message"]["text"]
    return response_text.replace("`", "")
```

---

## Daily Statistics Generation

The `DailyStatsService` uses GPT to generate daily summaries:

```python
DAILY_SUMMARY_PROMPT = """
Ты — внимательный и заботливый психолог. Твоя задача — проанализировать дневные записи пользователя и дать общую характеристику дня.

Проанализируй предоставленные тексты дневниковых записей за день и представь результат в формате JSON:

{
  "dominant_emotion": "",
  "summary": ""
}

В поле dominant_emotion укажи эмоцию из: angry, disgust, fearful, happy, neutral, sadness, surprised.
В поле summary напиши общее текстовое резюме дня, объединив все записи. Пиши summary от второго лица или используй безличные конструкции. Длина summary не должна превышать 500 символов.
"""
```

---

## Environment Variables

The following environment variables are required for ML services:

| Variable | Description |
|----------|-------------|
| `FOLDER_ID` | Yandex Cloud folder ID |
| `BUCKET_NAME` | Object Storage bucket name |
| `SECRET_KEY_ID` | IAM key ID for service account |
| `SECRET_KEY` | IAM secret key |

---

## Error Handling

### Fallback Response

When ML services are unavailable, the system returns a fallback response:

```python
def _get_fallback_response(self) -> Dict[str, Any]:
    return {
        "transcript": "Речь не распознана",
        "summary": "Не удалось проанализировать запись",
        "emotion": "neutral",
        "insights": ["Требуется повторная запись"]
    }
```

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| IAM token expired | Token lifetime exceeded | Implement automatic token refresh |
| File not found | Temporary file deleted before processing | Verify file persistence during processing |
| STT timeout | Audio too long or network issues | Increase timeout, implement retry logic |
| Invalid OGG Opus | Corrupted or incorrectly formatted file | Validate before processing |

---

## IAM Token Management

Yandex Cloud requires IAM tokens for authentication. Tokens are obtained via the service account key:

```python
def get_iam_token() -> str:
    """Obtain IAM token from Yandex Cloud"""
    with open(settings.SERVICE_ACCOUNT_KEY_FILE, 'r') as f:
        key_data = json.load(f)
    
    # JWT generation and token request logic
    # ...
```

---

## Performance Considerations

| Factor | Impact | Optimization |
|--------|--------|--------------|
| Audio conversion | CPU intensive | Process asynchronously |
| STT polling | Latency (5-15 seconds) | Use webhooks when available |
| GPT calls | 2 per recording (insight + summary) | Cache common responses |
| File cleanup | Storage accumulation | Delete temporary files after processing |

---

## Next Steps

- [Deployment Guide](../guides/deployment.md)
- [API Reference: Records](../api-reference/records.md) — audio upload endpoint details