# Testes e cobertura

Executar testes
```powershell
dotnet test
```

Cobertura com coverlet.collector
```powershell
dotnet test --collect:"XPlat Code Coverage"
```
Relatório gerado em TestResults/<run>/coverage.cobertura.xml (abra com extensões como Coverage Gutters no VS Code).