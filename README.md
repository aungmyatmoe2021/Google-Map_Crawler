# This is the first step if you want to use my crawler:

You have to pull my docker image from my public hub. use the command

- docker pull aungmyatmoe/google-map-crawler-app

# Windows (Command Prompt / CMD):

docker run --rm -v "%cd%/input.txt:/app/input.txt" -v "%cd%/output:/app/output" google-map-crawler-app:1.0

# Mac / Linux / Git Bash:

docker run --rm -v "$(pwd)/input.txt:/app/input.txt" -v "$(pwd)/output:/app/output" google-map-crawler-app:1.0
