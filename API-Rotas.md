# API

Base: /api/weather

- GET /capitals
- GET /current/{city}/{state}
- GET /historical/{city}/{state}?startDate=YYYY-MM-DDTHH:mm:ss&endDate=YYYY-MM-DDTHH:mm:ss
- GET /statistics/{city}/{state}?date=YYYY-MM-DD
- GET /chart-data/{city}/{state}?startDate=...&endDate=...
  - Retorna: labels, temperatureData[{temperature,minTemp,maxTemp}], humidityData[{humidity}]

Use o Swagger para exemplos e modelos.