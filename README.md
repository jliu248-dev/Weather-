# Weather App

A Flask web app that shows the current weather for San Jose, or for any U.S. zip code. It looks up the zip code's location with the Zippopotam.us API and gets the forecast from the Open-Meteo API (no API keys needed). It shows a friendly error if either service is down.

Built for OMIS 107 (Santa Clara University, fall 2026), following the course labs.

**Tools:** Python, Flask, requests, REST APIs

## Run it

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
flask --app app run
```
