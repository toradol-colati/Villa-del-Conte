# Valeria Toraldo, nutrizionista: architettura e dipendenze

Stato: **bozza**, dicembre 2026. Mancano ancora i contenuti reali (testi del profilo,
listino prezzi, indirizzo, foto): ovunque serva, si usano segnaposto marcati `[segnaposto]`.

Questa cartella e' esclusa dal deploy di villa-del-conte.com tramite `.vercelignore`.
Quando il progetto parte davvero, va spostato in un repository suo (vedi "Hosting").

## Cosa costruiamo

| Pezzo | Serve a | Costo indicativo |
|---|---|---|
| Sito one-page mobile-first | profilo, servizi, prezzi, dove riceve, contatti, pulsante Prenota | dominio ~10-20 EUR/anno, hosting 0 EUR |
| Scheda Google Business Profile | farsi trovare su Google Maps e nella ricerca locale | 0 EUR |
| QR verso il sito | biglietto da visita, studio, ricette | 0 EUR |
| Card Apple / Google Wallet (opzionale, fase 2) | "biglietto da visita" nel telefono del paziente con QR al sito | vedi sezione Wallet |

**Niente app nativa.** Vedi in fondo "Perche' non un'app".

## Flusso

```
 Google Maps / ricerca ──┐
 QR (biglietto, studio) ─┼──>  sito one-page  ──>  Prenota  ──>  WhatsApp (messaggio precompilato)
 card Wallet (fase 2) ───┘         │                         └─>  telefono
                                   └─> mappa (si carica solo al click)
 Valeria registra l'appuntamento in Theia Studio  ──(sync)──>  Google Calendar
```

## Stack

- **HTML, CSS e JavaScript vanilla**, come villa-del-conte.com. Una pagina, nessun build,
  nessun framework. Per una one-page e' la scelta che costa meno da mantenere.
- **Font self-hosted** (file woff2 nel repo) invece di Google Fonts da CDN: niente richieste a
  terzi, quindi niente consenso da chiedere.
- **Mappa caricata solo al click**, stesso schema gia' usato su villa-del-conte.com:
  evita il cookie banner.
- **Nessun form di contatto.** Un form su un sito di nutrizione raccoglierebbe facilmente
  dati sanitari (categoria particolare, art. 9 GDPR). WhatsApp, telefono ed email bastano.
- **Analytics:** nessuno all'inizio. Se servira', uno senza cookie (Plausible o simile).
- Dati strutturati `schema.org` di tipo `MedicalBusiness` / `Person` con indirizzo, orari e
  telefono, coerenti con la scheda Google.
- Lingua: solo italiano all'inizio.

## Hosting e dominio

- **Hosting consigliato: Cloudflare Pages o Netlify, piano gratuito**, collegati a un
  repository GitHub dedicato (es. `valeria-toraldo`). Ogni push su `main` pubblica.
- **Attenzione a Vercel:** il piano gratuito Hobby e' per uso non commerciale. Il sito di
  un'attivita' professionale richiederebbe il piano Pro a pagamento. Da verificare sui termini
  attuali prima di decidere.
- **Dominio:** da scegliere e registrare (es. `valeriatoraldo.it`, `[segnaposto]`).
  Un `.it` costa circa 10-20 EUR l'anno a seconda del registrar.
- **Email sul dominio** (es. `info@...`): opzionale; molti registrar offrono l'inoltro gratuito
  a una casella esistente.

## Prenotazione e Theia Studio (da verificare)

Cosa risulta dalla [pagina pubblica di Theia Studio](https://www.theia.it/theia-studio),
letta il 14/12/2026:

- e' un gestionale per nutrizionisti: anamnesi, piano alimentare, app per i pazienti;
- l'agenda la gestisce il professionista; gli appuntamenti si possono **sincronizzare con
  Google Calendar**;
- **non e' menzionata** una prenotazione online da parte del paziente (pagina pubblica,
  link o widget da mettere nel sito), ne' promemoria automatici, ne' API;
- prezzo: 19,90 EUR/mese o 199 EUR/anno, piano unico.

Quindi, finche' Theia non conferma il contrario:

1. **Opzione base (consigliata per partire):** il pulsante Prenota apre WhatsApp con un
   messaggio precompilato (`https://wa.me/39XXXXXXXXXX?text=...`); sotto c'e' il telefono.
   Valeria conferma e inserisce l'appuntamento in Theia. Zero costi, zero integrazioni.
2. **Opzione self-service:** una pagina di prenotazione di Google Calendar
   ("appointment schedule"). Con un account Google gratuito si puo' avere **una** pagina di
   prenotazione; piu' pagine o pagamenti richiedono un abbonamento. Funziona solo se la
   sincronizzazione Theia <-> Google Calendar e' **bidirezionale**, altrimenti si rischiano
   doppie prenotazioni.

Domande da fare all'assistenza Theia:

- Esiste una prenotazione online per i pazienti (link pubblico o widget)?
- La sincronizzazione con Google Calendar e' in entrambe le direzioni?
- L'app paziente puo' mostrare o richiedere appuntamenti?

## Card Wallet (fase 2, opzionale)

Una card statica: nome, qualifica, telefono, indirizzo, QR verso il sito. Non cambia nel
tempo, quindi non servono aggiornamenti push.

- **Apple Wallet:** il file `.pkpass` va firmato con un certificato "Pass Type ID", che
  richiede l'**Apple Developer Program** (circa 99 USD/anno, prezzo da verificare). La firma
  si puo' fare con la libreria open source `passkit-generator` (Node.js), una volta sola.
- **Google Wallet:** "generic pass" emesso da un account issuer gratuito nella Google Pay &
  Wallet Console; il paziente lo aggiunge da un link "Salva in Google Wallet".
- **Alternativa senza programmazione:** servizi a pagamento che generano i pass per entrambe
  le piattaforme (canone mensile, da confrontare).
- **Alternativa a costo zero:** QR stampato + icona "aggiungi a schermata Home" del sito
  (manifest web). Copre gran parte dell'utilita' della card. Proposta: partire da qui e fare
  la card Wallet solo se Valeria la vuole davvero.

## Google Business Profile

- Gratuito. Richiede un indirizzo e una verifica (video o cartolina, la sceglie Google).
- Categoria: "Nutrizionista". Campi da compilare: orari, telefono, sito, link di
  prenotazione (lo stesso del pulsante Prenota), foto dello studio.
- Nome, indirizzo e telefono devono essere **identici** su sito, scheda e card.
- Nessuna recensione inventata o sollecitata in cambio di qualcosa.

## Aspetti legali e di contenuto (da verificare)

- In pie' di pagina: P. IVA, numero di iscrizione all'albo (es. Ordine dei Biologi o
  Albo dei Dietisti, a seconda del titolo), PEC.
- La pubblicita' sanitaria deve essere informativa: niente promesse di risultato, niente
  prima/dopo. Da verificare con le indicazioni dell'Ordine di appartenenza.
- Pagina privacy (anche se non ci sono form) e informazioni sulla mappa caricata al click.

## Cosa serve da Valeria

- [ ] Testo del profilo (formazione, approccio, iscrizione all'albo)
- [ ] Elenco servizi e listino prezzi
- [ ] Indirizzo dello studio, orari, giorni
- [ ] Numero WhatsApp / telefono, email
- [ ] 3-6 foto: ritratto, studio, eventuale ingresso
- [ ] Dominio scelto
- [ ] Risposta di Theia alle domande sopra

## Perche' non un'app

- **Due app, non una:** iOS e Android vanno sviluppate (o almeno compilate, testate e
  pubblicate) separatamente. Un'app anche semplice, fatta da un professionista, costa in
  genere migliaia di euro.
- **Costi fissi ogni anno:** account Apple Developer (~99 USD/anno), account Google Play,
  revisione degli store a ogni aggiornamento, e manutenzione obbligatoria quando escono nuove
  versioni di iOS e Android, anche se l'app non cambia.
- **Nessun vantaggio per il paziente:** i pazienti hanno gia' l'app di Theia per piano
  alimentare e diario. Una seconda app da scaricare per vedere indirizzo e prezzi verrebbe
  usata pochissimo.
- **Il sito fa le stesse cose:** si apre da un link o da un QR senza installare nulla, si
  trova su Google, e si puo' aggiungere alla schermata Home come un'icona.

## Grafiche

Vedi [`grafiche/index.html`](grafiche/index.html): palette, tipografia e mockup di sito,
card Wallet e scheda Google. Si apre direttamente nel browser.
