FROM python:3.11-slim

WORKDIR /app

# Avoid Python buffering and pyc files
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Install dependencies first for better layer caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create directory for sqlite DB inside container
RUN mkdir -p /data

# Flask app will use this DB path inside container
ENV DB_PATH=/data/todo.db

EXPOSE 5000

CMD ["python", "app.py"]