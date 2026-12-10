---
sidebar_position: 9
title: "Chiavi API e API pubblica"
---

# Chiavi API e API pubblica

Una chiave API permette a uno script o a uno strumento di usare i tuoi dati scolastici senza accedere dal
browser. Funziona con un'app di IA tramite MCP e con una parte dell'API REST. Una chiave raggiunge solo i
tuoi dati.

::: warning Tratta una chiave come una password
Chiunque abbia la chiave può leggere ciò che hai consentito. Schuly la mostra una sola volta. Se viene
compromessa, revocala.
:::

## Crea una chiave

1. Apri [app.schuly.dev](https://app.schuly.dev) e accedi.
2. Nella barra laterale, sotto **AI**, scegli **MCP**.
3. Sotto **API keys**, scegli **Create key**.
4. Inserisci un nome, scegli quando scade la chiave e imposta le autorizzazioni per ogni area.
5. Copia la chiave e conservala in un posto sicuro. Schuly non la mostra più.

Le chiavi iniziano con `schuly_pat_`. Le vecchie chiavi che iniziano con `schuly_mcp_` continuano a
funzionare.

## Scegli cosa può fare una chiave

Per ogni area, come le note o le verifiche, scegli **Off**, **Read** o **Read & write**. Una chiave
funziona solo dove l'hai consentito, e puoi modificare le autorizzazioni in seguito. La modifica vale
subito. L'elenco delle chiavi mostra dove funziona ogni chiave (MCP, API REST) e i suoi ambiti (scope).

## Chiama l'API

Invia la chiave come token Bearer:

```sh
curl -H "Authorization: Bearer schuly_pat_YOUR_KEY" https://<server>/api/Exams
```

Sostituisci `<server>` con l'indirizzo del tuo server Schuly. Una chiave può chiamare solo le operazioni
elencate nel documento OpenAPI pubblico, e ognuna richiede l'ambito indicato. Qualsiasi altro endpoint
risponde `403`. Il documento si trova qui:

```text
https://<server>/openapi/public.json
```

## Limiti

- Ogni chiave è limitata a 120 richieste al minuto e 10.000 richieste al giorno.
- Puoi avere al massimo 10 chiavi attive e creare al massimo 10 chiavi all'ora.
- Il corpo delle richieste è limitato a 1 MB.
- Se superi un limite, l'API risponde `429` con un'intestazione `Retry-After`. Attendi quel numero di secondi, poi riprova.
- Una chiave senza data di scadenza scade dopo 90 giorni.

## Vedi l'attività e revoca una chiave

Apri una chiave e scegli **Recent activity** per vedere le sue ultime chiamate: l'interfaccia (MCP o
REST), il metodo, il percorso e il risultato. Schuly non registra il contenuto delle richieste. Per
bloccare una chiave, scegli **Revoke**. Smette di funzionare subito.
