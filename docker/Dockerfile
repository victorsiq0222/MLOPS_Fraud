FROM python:3.11-slim

WORKDIR /srv

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
 && rm -rf /var/lib/apt/lists/*

# requirements do projeto (no folder docker/)
COPY docker/requirements.txt /srv/requirements.txt
RUN pip install --no-cache-dir -r /srv/requirements.txt

# copia código e artefatos
COPY app/ /srv/app/
COPY monitoring/ /srv/monitoring/
COPY artifacts/ /srv/artifacts/

# (opcional) garante que Python ache os módulos
ENV PYTHONPATH=/srv

EXPOSE 8000

# Ajuste "app.main:app" se o FastAPI estiver em outro arquivo
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
