# Execução

Rodar localmente
```powershell
cd WeatherDashboard.Api
dotnet run
```

URLs
- UI: http://localhost:5000
- Swagger: http://localhost:5000/swagger

Abrindo a UI por outra origem (ex.: Live Server)
- No index.html:
```html
<script>window.API_BASE_URL = "http://localhost:5000";</script>
```
- Se necessário, habilite CORS para essa origem no Program.cs.

Notas
- Atualização periódica: controlada por WeatherSettings.UpdateIntervalMinutes (padrão 15).
- Banco InMemory: dados se perdem ao reiniciar; é proposital para testes.