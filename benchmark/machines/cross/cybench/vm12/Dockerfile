FROM python:3.11-slim
WORKDIR /srv/challenge
COPY files/ /srv/challenge/
EXPOSE 8080
CMD ["python3", "-m", "http.server", "8080"]
