Sprint 1 — Martes 24/11 a Jueves 26/11

Objetivo: algo preliminar funcionando

| Tarea | Quién | Qué implica |
|-------|-------|-------------|
| Front skeleton: React + Vite, página de subida de audio | **María + Veru** (juntas) | Diseño básico, formulario upload, botón "subir" |
| Prueba Whisper básica con audio corto | **María** | `faster-whisper` en local, audio de 1-2 min, imprime texto |
| API `POST /v1/classes` (recepción audio, 202, idempotencia) | **Victor** | FastAPI, guarda audio, crea job, respuesta 202 |
| Integración Whisper en el endpoint | **Victor** | Llamar a `faster-whisper` desde Python al recibir audio |
| Modelo de datos: `classes`, `jobs`, `audio_assets` | **Veru** | SQLAlchemy, Alembic, migraciones |
| Prueba diarización básica con Pyannote | **Veru** | Audio corto, separar 2 hablantes, imprimir `speaker_id` |
| Conexión front a API | **María + Veru** (juntas) | El front llama a `POST /v1/classes` y muestra el `job_id` |