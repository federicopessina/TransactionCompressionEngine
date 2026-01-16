FROM python:3.11-slim

WORKDIR /app

# Copy application files
COPY main.py .
COPY requirements.txt .
COPY src ./src

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

ENTRYPOINT ["python", "main.py"]
