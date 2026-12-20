FROM python:3.11-slim

RUN apt-get update \
    && apt-get install -y ffmpeg curl unzip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

RUN curl -L -o /tmp/vosk-model.zip \
    https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip \
    && unzip -q /tmp/vosk-model.zip -d /app \
    && rm /tmp/vosk-model.zip

ENV VOSK_MODEL_PATH=/app/vosk-model-small-en-us-0.15

COPY app.py .

CMD ["gunicorn", "--bind", "0.0.0.0:10000", "--workers", "1", "--timeout", "300", "app:app"]