ARG PYTHON_IMAGE=python:3.13-slim-bookworm
FROM ${PYTHON_IMAGE}

WORKDIR /app
ENV PYTHONUNBUFFERED=1

COPY app.py index.html ./
RUN install -d -o 10001 -g 10001 /data

USER 10001:10001
EXPOSE 8000
CMD ["python", "app.py"]
