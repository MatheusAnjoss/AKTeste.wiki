# Deploy

Build de Release
```powershell
cd WeatherDashboard.Api
dotnet publish -c Release -o .\publish
```

Executar com Kestrel
```powershell
.\publish\WeatherDashboard.Api.exe
```

IIS (resumo)
- Instale o ASP.NET Core Hosting Bundle.
- Crie um App Pool sem Managed Code.
- Aponte o site/app para a pasta publish.
- Configure variáveis de ambiente (ex.: OpenWeatherMap:ApiKey) no nível do site.

Configurações de produção
- Use appsettings.Production.json ou variáveis de ambiente.
- Ajuste WeatherSettings.UpdateIntervalMinutes conforme a necessidade.