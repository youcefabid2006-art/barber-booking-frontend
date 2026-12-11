# Coupeo

**Piattaforma SaaS di prenotazione online per barbieri, parrucchieri e centri estetici.**

Ogni attività ha la propria pagina pubblica, dove i clienti prenotano in pochi passaggi dal telefono, e il proprio gestionale, dove il titolare organizza agenda, personale, servizi e prodotti. Il progetto è pensato per il mercato algerino e francofono: interfaccia in francese, prezzi in dinari (DA), orari nel fuso `Africa/Algiers`.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white)

**Demo:** [coupeo.vercel.app/shop/salon-beauty ; coupeo.vercel.app/shop/barberia-picasso] · **Backend:** [https://github.com/youcefabid2006-art/barber-booking-backend.git]

---

## Screenshot

| Pagina pubblica | Prenotazione | Agenda del gestionale |
|:---:|:---:|:---:|
| ![Vetrina](docs/screenshots/vetrina.png) | ![Prenotazione](docs/screenshots/prenotazione.png) | ![Agenda](docs/screenshots/agenda.png) |

---

## Funzionalità

### Per i clienti (pagina pubblica `/shop/<nome-attività>`)

- **Vetrina dell'attività:** copertina, indirizzo con link a Google Maps, telefono, social, orari di apertura e team.
- **Servizi divisi per categoria**, con durata e prezzo.
- **Prenotazione guidata in 5 passaggi:** scelta del collaboratore (o "primo disponibile"), giorno e orario, dati personali, verifica del numero con codice OTP, conferma.
- **Solo orari realmente prenotabili:** gli slot vengono calcolati dal server in base ai turni del personale, alla durata del servizio e agli appuntamenti già presi. Gli orari non compatibili con la durata del servizio sono mostrati sbiaditi.
- **"Le mie prenotazioni" senza account:** a ogni prenotazione il server genera un token segreto che resta nel browser del cliente; nel database viene salvato solo il suo hash.
- **Boutique:** catalogo prodotti con categorie, ricerca che ignora gli accenti e lista dei preferiti con quantità e totale (catalogo informativo, senza pagamento online).

### Per le attività (gestionale `/admin`)

- **Accesso protetto** con nome dell'attività e password (token JWT).
- **Agenda** con quattro viste: *Jour* (una colonna per collaboratore con i suoi turni), *Semaine*, *Mois* e *Liste* con ricerca per cliente o telefono. Filtri per collaboratore e servizio, appuntamenti sovrapposti affiancati, linea dell'ora attuale e un colore per ogni collaboratore.
- **Turni settimanali** di ogni collaboratore, con selettore dell'orario ottimizzato per il telefono.
- **Gestione di servizi, collaboratori e prodotti**, con modifica direttamente nell'elenco.
- **Informazioni pubbliche** dell'attività: descrizione, contatti, social e orari di apertura.

### Per l'amministratore della piattaforma (`/master`)

- Creazione, modifica ed eliminazione delle attività.
- Impostazione della password di ogni attività e accesso diretto al suo gestionale.
- Caricamento delle immagini della vetrina su Supabase Storage.

### Temi grafici

Il tipo di attività sceglie automaticamente il tema: **barber** (toni neutri e scuri) oppure **beauty** (crema, oro e cipria, con font dedicati). I colori sono variabili CSS collegate a Tailwind, quindi tutti i componenti cambiano tema senza modifiche al codice.

---

## Architettura

```mermaid
flowchart LR
    U["Cliente / Attività<br/>(browser, telefono)"] --> F["Frontend React<br/>Vercel"]
    F -- "API REST (JSON)<br/>JWT per le aree riservate" --> B["Backend FastAPI<br/>Render"]
    B --> D[("PostgreSQL<br/>Supabase")]
    B --> S["Supabase Storage<br/>immagini"]
```

| Livello | Tecnologie |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Axios |
| Backend | Python, FastAPI, SQLAlchemy 2, Pydantic, PyJWT, passlib/bcrypt |
| Database | PostgreSQL su Supabase |
| Hosting | Vercel (frontend), Render (backend) |

**Multi-tenancy.** Tutte le attività condividono la stessa piattaforma ma i dati restano separati: ogni rotta del gestionale controlla che la risorsa richiesta (servizio, collaboratore, prenotazione, prodotto) appartenga all'attività del token, altrimenti risponde `403`.

**Modello dati.** 10 tabelle: attività, collaboratori, turni, servizi, prodotti, appuntamenti, utenti amministratori e tre tabelle per sessioni OTP, registro degli invii e blocchi.

---

## Sicurezza

- **Password** salvate solo come hash bcrypt.
- **Autenticazione JWT** per il gestionale; l'area master ha un token separato. In caso di token scaduto il frontend torna da solo alla schermata di login.
- **Verifica del telefono con codice OTP** (6 cifre, valido 10 minuti, massimo 5 tentativi), con limiti contro gli abusi:
  - 60 secondi di attesa tra due richieste per lo stesso numero;
  - massimo 3 codici ogni 10 minuti e 5 al giorno per numero, 20 all'ora per indirizzo IP;
  - tetto giornaliero totale configurabile;
  - blocchi progressivi dopo troppi errori (da 10 minuti fino a 24 ore).
- **Limiti sulle prenotazioni:** una al giorno per numero, al massimo tre prenotazioni future attive, stesso nome per lo stesso numero.
- **Validazione lato server:** il backend ricontrolla sempre che l'orario sia ancora libero prima di salvare una prenotazione.
- **Segreti solo in variabili d'ambiente** e documentazione Swagger disattivata in produzione.

---

## Struttura del repository

```text
frontend/src/
├── pages/                 # ShopPage (pubblica), AdminDash (gestionale), MasterDash
├── components/            # vetrina, servizi, dettagli, prenotazioni del cliente, Boutique
│   └── booking/           # prenotazione: un componente per passaggio + funzioni di supporto
├── components_admin/      # login, popup, tab del gestionale
│   ├── agenda/            # viste Jour / Semaine / Mois / Liste e calcoli su date e orari
│   └── negozio/           # informazioni, servizi, collaboratori e prodotti
├── components_master/     # dashboard master
├── hooks/                 # logica delle tab del gestionale e tema grafico
├── api.js                 # tutte le chiamate al backend
└── index.css              # temi barber / beauty

backend/
├── main.py                # app FastAPI, CORS, router
├── models.py, schemas.py  # tabelle (SQLAlchemy) e validazione (Pydantic)
├── auth.py                # bcrypt e JWT
├── routers/
│   ├── public/            # vetrina, disponibilità, OTP, prenotazioni
│   ├── admin.py           # gestionale delle attività
│   └── master.py          # amministrazione della piattaforma
└── utils/
    ├── operations.py      # calcolo degli orari disponibili
    └── limits.py          # limiti di sicurezza, OTP e blocchi
```

---

## API principali

Tutte le rotte hanno il prefisso `/api/v1`.

| Area | Rotte |
|---|---|
| Pubblica | `GET /shops/{slug}` · `GET /availability` · `POST /request-otp` · `POST /bookings/` · `POST /shops/{id}/my-bookings` |
| Gestionale (JWT) | `POST /admin/login` · prenotazioni, servizi, collaboratori, turni, prodotti e dati dell'attività |
| Master | `POST /master/login` · gestione attività, password, accesso al gestionale, caricamento immagini |

---

## Avvio in locale

**Backend** (Python 3.11 o superiore)

```bash
python -m venv .venv
source .venv/bin/activate        # su Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload        # http://localhost:8000/docs
```

File `.env` richiesto:

```env
DATABASE_URL=postgresql://...
SECRET_KEY=...
MASTER_KEY=...
SUPABASE_URL=...
SUPABASE_SERVICE_KEY=...
SUPABASE_BUCKET=shop-images
OTP_DAILY_CAP=150
OTP_AUTO_SHOP_IDS=1              # attività demo: il codice OTP viene confermato in automatico
```

**Frontend** (Node.js 20 o superiore)

```bash
npm install
npm run dev                      # http://localhost:5173
```

In sviluppo il frontend chiama in automatico il backend su `http://localhost:8000`.

---

## Prossimi passi

- [ ] Collegare un provider SMS: oggi l'invio è già isolato in un'unica funzione, che in questa versione scrive il codice nei log del server.
- [ ] Annullamento della prenotazione da parte del cliente.
- [ ] Test automatici per il calcolo degli orari e per i limiti di sicurezza.
- [ ] Interfaccia in arabo.

---

## Autore

**Youcef Abid** · Studente di Ingegneria Informatica

© 2026 Youcef Abid. Tutti i diritti riservati. Il codice è pubblicato a scopo di portfolio.
