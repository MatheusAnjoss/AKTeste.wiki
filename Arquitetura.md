# Arquitetura

Lógica (alto nível)
```mermaid
flowchart LR
U[Usuário] --> B[Frontend (HTML/CSS/JS - wwwroot)]
B --> A[API .NET 8 (/api/weather)]
A --> O[OpenWeatherMap API]
A --> D[EF Core InMemory (persistência)]
```

Física
```mermaid
flowchart TB
subgraph Client
  Browser[Browser]
end
subgraph Server
  Kestrel[ASP.NET Core (API + arquivos estáticos)]
  DB[(EF Core InMemory)]
end
Browser --> Kestrel
Kestrel --> DB
Kestrel -->|HTTP| OpenWeatherMap
```

Observações
- API serve a UI estática e expõe endpoints REST.
- Serviço em background coleta e persiste leituras a cada 15 min.