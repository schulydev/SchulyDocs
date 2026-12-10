---
sidebar_position: 9
title: API-Keys und öffentliche API
---

# API-Keys und öffentliche API

Mit einem API-Key kann ein Skript oder ein Tool deine Schuldaten ohne Anmeldung im Browser nutzen. Er
funktioniert mit einer KI-App über MCP und mit einem Teil der REST-API. Ein Key erreicht nur deine eigenen
Daten.

::: warning Behandle einen Key wie ein Passwort
Wer den Key hat, kann lesen, was du erlaubt hast. Schuly zeigt ihn nur einmal an. Wenn er in falsche Hände
gerät, widerrufe ihn.
:::

## Key erstellen

1. Öffne [app.schuly.dev](https://app.schuly.dev) und melde dich an.
2. Wähle in der Seitenleiste unter **AI** den Eintrag **MCP**.
3. Wähle unter **API keys** die Option **Create key**.
4. Gib einen Namen ein, wähle, wann der Key abläuft, und lege die Berechtigungen für jeden Bereich fest.
5. Kopiere den Key und bewahre ihn sicher auf. Schuly zeigt ihn nicht noch einmal an.

Keys beginnen mit `schuly_pat_`. Ältere Keys mit `schuly_mcp_` funktionieren weiterhin.

## Wählen, was ein Key darf

Wähle für jeden Bereich, zum Beispiel Noten oder Prüfungen, **Off**, **Read** oder **Read & write**. Ein
Key funktioniert nur dort, wo du es erlaubt hast, und du kannst die Berechtigungen später ändern. Die
Änderung gilt sofort. Die Key-Liste zeigt, wo jeder Key funktioniert (MCP, REST-API), und seine Scopes.

## API aufrufen

Sende den Key als Bearer-Token:

```sh
curl -H "Authorization: Bearer schuly_pat_YOUR_KEY" https://<server>/api/Exams
```

Ersetze `<server>` durch die Adresse deines Schuly-Servers. Ein Key kann nur die Operationen aufrufen, die im
öffentlichen OpenAPI-Dokument stehen, und jede braucht den dort genannten Scope. Jeder andere Endpunkt
antwortet mit `403`. Das Dokument liegt unter:

```text
https://<server>/openapi/public.json
```

## Limits

- Jeder Key ist auf 120 Anfragen pro Minute und 10'000 Anfragen pro Tag begrenzt.
- Du kannst höchstens 10 aktive Keys haben und höchstens 10 Keys pro Stunde erstellen.
- Request-Bodys sind auf 1 MB begrenzt.
- Bei Überschreitung antwortet die API mit `429` und einem `Retry-After`-Header. Warte so viele Sekunden und versuche es dann erneut.
- Ein Key ohne Ablaufdatum läuft nach 90 Tagen ab.

## Aktivität ansehen und Key widerrufen

Öffne einen Key und wähle **Recent activity**, um seine neusten Aufrufe zu sehen: die Schnittstelle (MCP
oder REST), die Methode, die Route und das Ergebnis. Schuly speichert keine Inhalte der Anfragen. Um einen
Key zu stoppen, wähle **Revoke**. Er funktioniert sofort nicht mehr.
