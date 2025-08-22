# Instalação

Pré-requisitos
- Windows 10/11
- .NET SDK 8.0+
- Git

Passos
1) Clonar o repositório:
```powershell
git clone https://github.com/SEU-USUARIO/SEU-REPO.git
cd SEU-REPO/WeatherDashboard.Api
```
2) Configurar a chave da OpenWeatherMap em appsettings.json:
```json
{
  "OpenWeatherMap": { "ApiKey": "<SUA_CHAVE_AQUI>" },
  "WeatherSettings": { "DefaultCity": "São Paulo", "UpdateIntervalMinutes": 15 }
}
```
3) Restaurar pacotes:
```powershell
dotnet restore
```