# AdManager API

Ett RESTful Web API för att hantera annonser, byggt med ASP.NET Core, Entity Framework Core och SQL Server (Code First).

## Tekniker

- ASP.NET Core Web API (.NET 9)
- Entity Framework Core med SQL Server
- Code First med migreringar
- Swashbuckle för Swagger UI

## Kom igång

1. Klona repot och öppna solutionen i Visual Studio.
2. Kontrollera anslutningssträngen i `appsettings.json` så att den pekar på din SQL Server-instans.
3. Skapa databasen via Package Manager Console:

```powershell
Update-Database
```

4. Starta applikationen och öppna Swagger UI på `/swagger`.

Alla endpoints kan testas direkt i Swagger UI.

## Entiteten Ad

| Fält | Typ | Beskrivning |
|---|---|---|
| `Id` | `int` | Primärnyckel, sätts av databasen |
| `Title` | `string` | Rubrik, obligatorisk, max 100 tecken |
| `Description` | `string` | Beskrivning, max 500 tecken |
| `Price` | `decimal(18,2)` | Pris, får inte vara negativt |

## Endpoints

| Metod | Route | Beskrivning | Statuskoder |
|---|---|---|---|
| GET | `/Ads` | Lista alla annonser | 200 |
| GET | `/Ads/{id}` | Hämta en annons | 200, 404 |
| POST | `/Ads` | Skapa en annons | 201, 400 |
| PUT | `/Ads/{id}` | Total uppdatering | 200, 400, 404 |
| PATCH | `/Ads/{id}` | Partiell uppdatering | 200, 400, 404 |
| DELETE | `/Ads/{id}` | Ta bort en annons | 204, 404 |

### Exempel: skapa en annons

```http
POST /Ads
Content-Type: application/json

{
  "title": "Cykel i bra skick",
  "description": "Crescent 21-växlad, nytt bakhjul.",
  "price": 1500
}
```

Svar `201 Created` med en `Location`-header som pekar på den nya resursen.

### Exempel: partiell uppdatering

```http
PATCH /Ads/1
Content-Type: application/json-patch+json

[
  {
    "path": "/price",
    "op": "replace",
    "value": 1250
  }
]
```

Bara de fält som nämns i operationerna ändras — övriga behåller sina värden.

## Validering

Inkommande data valideras med dataannotations på modellerna (`CreateAd`, `UpdateAd`, `PatchAd`). Ogiltig data returnerar `400 Bad Request` med ett `ValidationProblemDetails`-svar som anger vilket fält som är felaktigt. Resurser som inte finns returnerar `404 Not Found`.

## Projektstruktur

```
AdManager.Api/
├── Controllers/
│   └── AdController.cs
├── Entities/
│   └── Ad.cs
├── Models/
│   ├── CreateAd.cs
│   ├── UpdateAd.cs
│   └── PatchAd.cs
├── Data/
│   └── AdDbContext.cs
└── Migrations/
```
