# TechDesk

Sistema di gestione degli interventi di assistenza tecnica per un centro di riparazione informatica.

Progetto scolastico ideato da **Davide Cesari** e **Federico Esposito**.

## Descrizione

TechDesk permette di registrare clienti, dispositivi e interventi di assistenza, e di seguire ogni pratica dall'apertura alla conclusione. Il personale (amministratore e tecnici) gestisce gli interventi; i clienti possono consultare in sola lettura lo stato delle proprie riparazioni.

Al centro del progetto c'è un backend che espone i dati con **API REST** e, in una seconda fase, gli stessi servizi come **server MCP**, così che un assistente IA possa usarli per conto di un utente che ha fatto l'accesso, con i suoi stessi permessi.

## Tecnologie

- Java 21 con Spring Boot
- PostgreSQL
- Autenticazione con JWT (ruoli: amministratore, tecnico, cliente)
- MCP (Model Context Protocol) per l'uso da parte di un assistente IA
- Documentazione in Markdown, diagrammi in Mermaid

## Stato del progetto

Fino a Natale si scrivono i documenti; il codice parte dopo, sulla base del Documento 2.

| Fase | Scadenza | Stato |
|------|----------|-------|
| Proposta (una pagina) | dom 06/12 | in corso |
| Documento 1: Analisi | dom 13/12 | da fare |
| Documento 2: Progetto | mar 22/12 | da fare |
| Implementazione del backend | dopo Natale | da fare |

## Documentazione

I documenti sono nella cartella `docs/`:

- `docs/proposta.md`: proposta del progetto
- `docs/documento-1-analisi.md`: requisiti, attori, casi d'uso
- `docs/documento-2-progetto.md`: componenti, ERD, contratto delle API, autenticazione, strumenti MCP, diagramma di sequenza, piano di lavoro

## Uso dell'IA

- **ChatGPT:** usato per una prima stesura della proposta (problema, utenti, funzionalità, risorse, esclusioni).
- **Claude:** usato per una revisione critica della bozza (punti ambigui, ruoli, permessi dell'assistente IA) e per una seconda stesura della proposta.
- **Scelte nostre:** l'accesso dei clienti in sola lettura, il collegamento tra cliente e account tramite l'email dell'anagrafica, i tecnici che vedono le assistenze aperte e ne scelgono una da avviare, e la scelta di tenere gli stati degli interventi uguali per personale e clienti.
- **Proposte da Claude e confermate da noi:** i quattro stati dell'intervento (preso in carico, in lavorazione, in attesa di ricambi, completato).
- Tutti i testi generati sono stati riletti e adattati da noi.

## Lavoro in coppia

Ogni compito del piano di lavoro ha una issue assegnata a chi lo svolge, e i commit mostrano chi ha scritto che cosa. La divisione delle risorse tra i due autori sarà indicata nel Documento 2.