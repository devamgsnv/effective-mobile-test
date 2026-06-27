FROM python:3.12-slim

WORKDIR /app

COPY app.py .

EXPOSE 8080

RUN useradd -m appuser
USER appuser

CMD ["python3", "app.py"]