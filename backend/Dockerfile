# Use the official Python image as a base
FROM python:3.13.18-slim

# Set the working directory inside the container
WORKDIR /app

# Copy the application code into the container
COPY . .

# Ensure the .env file is copied into the container
COPY .env .env

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Run the application
CMD ["python", "run.py"]