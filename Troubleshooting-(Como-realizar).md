# Troubleshooting

- Sem dados no gráfico
  - Verifique datas (start <= end).
  - Aguarde coleta (InMemory começa vazio) ou clique em “Hoje”.

- 401/403 na OpenWeatherMap
  - Verifique OpenWeatherMap:ApiKey e se a chave está ativa.

- Porta já em uso
  - Defina ASPNETCORE_URLS, ex.:
```powershell
$env:ASPNETCORE_URLS="http://localhost:5001"; dotnet run
```

- CORS ao abrir UI por outra origem
  - Defina window.API_BASE_URL no index.html e habilite CORS no Program.cs.