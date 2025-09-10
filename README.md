# TurnosApp — IPS (C# .NET 8 Console)

## Cómo ejecutar
```bash
# Desde la raíz de este repo
dotnet build
dotnet run --project src/TurnosApp
```

## Cómo correr pruebas
```bash
dotnet test tests/TurnosApp.Tests
```

## Estructura
- src/TurnosApp.Domain — Entidades y contratos
- src/TurnosApp.Application — Casos de uso/servicios
- src/TurnosApp.Infrastructure — Repositorios (memoria/JSON)
- src/TurnosApp — App de consola
- tests/TurnosApp.Tests — xUnit
