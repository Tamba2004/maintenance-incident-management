# MaintenanceSystem

Application web de gestion d'incidents de maintenance industrielle, développée avec Blazor Server, ASP.NET Core, Entity Framework Core et SQL Server.

## Fonctionnalités

- Création, liste et détail des incidents, avec priorité et statut.
- Cycle de statut d'un incident : ouvert, assigné, en cours, résolu.
- Assignation d'un technicien à un incident.
- Gestion des équipements et des techniciens.
- Page d'accueil de suivi.

## Technologies

- C# et ASP.NET Core
- Blazor Server
- Entity Framework Core avec migrations
- SQL Server (LocalDB)
- Services dédiés pour les incidents, les équipements et les techniciens

## Lancer le projet

1. Ouvrir MaintenanceSystem.slnx dans Visual Studio.
2. Créer la base de données avec les migrations : dotnet ef database update (la base s'appelle AirportMaintenanceDb).
3. Lancer le projet avec F5.

## Auteur

Wilfried Tamba Soh, étudiant en développement web au Collège LaSalle.
