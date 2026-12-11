FROM python:3.14.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install "uv==0.13.0" && uv pip install --system --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
