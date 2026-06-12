# Nutze ein offizielles Python-Image
FROM python:3.11-slim

# Verhindert, dass Python pyc-Dateien schreibt
ENV PYTHONDONTWRITEBYTECODE 1
# Garantiert, dass Konsolen-Ausgaben sofort angezeigt werden
ENV PYTHONUNBUFFERED 1

WORKDIR /app

# Installiere Abhängigkeiten
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt

# Kopiere den Rest des Backend-Codes
COPY . /app/

# Django läuft standardmäßig auf Port 8000
EXPOSE 8000

# Startet den Django-Entwicklungsserver
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]