FROM python:3.12.16-slim
LABEL org.opencontainers.image.source=https://github.com/vmenon04/minecraft \
      org.opencontainers.image.description="mc.vasumenon.com: Minecraft server status and the host machine's vital signs"

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ .

USER 65534:65534
EXPOSE 8000
# One worker, as under Apache: the status cache lives in the process.
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "8", "--worker-tmp-dir", "/dev/shm", "app:app"]
