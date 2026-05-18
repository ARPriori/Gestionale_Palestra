# PalestraHub - Sistema Gestionale per Palestre

Benvenuto nella repository ufficiale di **PalestraHub**, il sistema gestionale web progettato per ottimizzare l'organizzazione dei corsi, le iscrizioni e la vendita di abbonamenti per le palestre moderne.

---

## 👥 Il Team di Sviluppo

Il progetto è coordinato e sviluppato da un team di 5 specialisti:
*   **Diego Sozio - Project Manager**: Gestione scadenze, Gantt e coordinamento.
*   **Simone Giannotti - Backend Developer**: Logica applicativa, API e gestione Database.
*   **Asia Priori - Frontend Developer**: Interfaccia utente, responsive design e UX.
*   **Jacopo Candela - Tester**: Test funzionali, bug reporting e qualità del codice.
*   **Andrea Pertichini - DevOps & Maintainer**: Gestione CI/CD, branching strategy e repository GitHub.

---

## 🎯 Funzionalità Principali

### Moduli Standard:
*   **Autenticazione**: Registrazione utenti e login nell'area personale.
*   **Gestione Clienti**: Anagrafica e pannello di controllo utente.
*   **Abbonamenti**: Acquisto formule settimanali/mensili/annuali con calcolo automatico della scadenza e sistema di notifiche push/email.
*   **Prenotazione Corsi**: Prenotazione lezioni in tempo reale con tetto massimo di 15 partecipanti.
*   **Pannello Admin**: Dashboard per gli amministratori per inserire, modificare o eliminare corsi e lezioni.

### ✨ Funzionalità Innovative Proposte:
1. **Fitness Tracker Integrato**: Monitoraggio dei progressi fisici (peso, massimali, obiettivi) direttamente dal profilo utente.
2. **Online Shop Merchandise**: Negozio virtuale integrato nell'area personale per acquistare l'abbigliamento e gli accessori ufficiali della palestra (borracce, asciugamani, t-shirt).

---

## 🛠 Organizzazione e Strumenti di Lavoro

Per garantire la massima efficienza e trasparenza, il flusso di lavoro segue la metodologia Agile/Kanban tramite i seguenti strumenti:

### 📋 Trello Board & Flusso Kanban
La bacheca di progetto è suddivisa nelle 5 fasi standard del ciclo di vita del software:
`Backlog` -> `Da Fare (To Do)` -> `In Corso (In Progress)` -> `Testing` -> `Completato (Done)`

### ⏳ Diagramma di Gantt (PowerUp)
La pianificazione temporale prevede una gestione rigorosa di attività parallele e propedeutiche:
*   **Attività in Parallelo**: Sviluppo Frontend UI e Sviluppo API Backend procedono simultaneamente dopo la progettazione.
*   **Vincoli di Dipendenza**: Lo sviluppo delle funzionalità richiede l'approvazione preliminare dello *Schema del Database*. Il *Testing* può iniziare solo al completamento del codice su ambiente di staging.

### 🔗 Integrazione GitHub <-> Trello
La repository è collegata direttamente alle schede Trello tramite l'estensione ufficiale. Ogni scheda di sviluppo (es. *Feature Login*) genera automaticamente un branch dedicato (es. `feature/login`) per garantire la tracciabilità totale del codice.
