# U.S.D. Oratorio San Michele – App presenze (versione online, Firebase)

I dati sono su Firebase (gratuito per una società di queste dimensioni) e restano aggiornati su tutti i telefoni. I file dell'app stanno su GitHub Pages.

## PRIMA DI AGGIORNARE dalla versione locale
Se stai usando la v1,04 locale con dati inseriti: aprila, entra come Admin e premi **Backup** (scarica un file). Tienilo da parte.
(Il passaggio è comunque recuperabile: la v1,05 rileva i dati rimasti sul dispositivo e propone di importarli.)

## 1. Crea il progetto Firebase
1. https://console.firebase.google.com → **Aggiungi progetto** (Analytics non serve).
2. **Build → Authentication → Inizia → Email/password → Abilita**.
3. **Build → Firestore Database → Crea database** (modalità produzione, regione `eur3` o `europe-west`).
4. Scheda **Regole** di Firestore: incolla tutto `firestore.rules` e premi **Pubblica**. Sono le regole a far rispettare i ruoli: un Allenatore non può leggere né modificare altre squadre, il Direttore non può scrivere.
5. **Impostazioni progetto (ingranaggio) → Le tue app → Web (`</>`)**: registra l'app, scegli **Config**, copia i valori dell'oggetto `firebaseConfig` e incollali in `firebase-config.js`. La prima riga del file deve restare **`export const firebaseConfig = {`** (con `export`).

## 2. Pubblica su GitHub Pages
1. Nel repository carica **tutti** i file di questa cartella, sostituendo quelli vecchi (`version.json` compreso).
2. Se non l'hai già fatto: Settings → Pages → Deploy from a branch → `main` / root.
3. **Firebase → Authentication → Impostazioni → Domini autorizzati**: aggiungi `TUO-UTENTE.github.io`.

## 3. Primo avvio
1. Apri l'app, tocca **"Primo avvio dell'app?"** e crea l'Admin (una volta sola).
2. Se sul dispositivo c'erano i dati della versione locale, in Home compare il riquadro giallo **"Dati della versione precedente trovati"**: premi *Importa nel database online*.
   In alternativa, da **Ripristino** carichi il file di Backup della versione locale.
3. Da **Utenti** ricrea gli altri profili (le password della versione locale non si possono trasferire).

## Note
- Nome utente → internamente un'email fittizia (non reale): non esiste "password dimenticata". L'Admin usa **Revoca** (elimina profilo e nome utente) e ricrea l'utente, anche con lo stesso nome utente.
- Dopo una revoca resta in Firebase → Authentication → Users una voce orfana (solo email fittizia e password cifrata): non dà accesso a nulla e si può cancellare a mano quando vuoi. L'app non può cancellarla da sola senza i servizi a pagamento di Firebase.
- **Compleanni (v1,08):** ripubblica le regole (sezione `birthdays`). Quando l'Admin apre l'app, i compleanni si sincronizzano da soli dall'anagrafica (serve la data di nascita). Ogni utente, di qualsiasi squadra, vede il messaggio di auguri il giorno del compleanno.
- Aggiornando dalla v1,06 ripubblica le **regole** (`firestore.rules`): è stata aggiunta la sezione `usernames`. Gli utenti già esistenti continuano ad accedere normalmente.
- Backup/Ripristino: il backup contiene giocatori, allenamenti, partite e impostazioni. Il ripristino aggiunge/sovrascrive senza cancellare altro.
- Le foto sono ridimensionate (200 px) e salvate dentro Firestore: non serve Firebase Storage.
- I dati richiedono connessione internet.
- Aggiornamenti: cambia `VER` in `index.html`, `version.json` e il nome della cache in `sw.js`, poi ricarica i file su GitHub. Gli utenti vedranno il banner "Nuova versione disponibile".

## Se la creazione di un utente dà "permission-denied"
Quasi sempre le regole di Firestore pubblicate non sono l'ultima versione. In Firebase → Firestore Database → **Regole**: il testo deve contenere le sezioni `match /usernames/{name}` e `match /birthdays/{id}`. Se mancano, cancella tutto, incolla di nuovo `firestore.rules` e premi **Pubblica**. Da v1,09 il messaggio indica anche il passaggio che ha fallito.

## Password degli utenti (v1,11)
Le password degli utenti creati dalla v1,11 in poi sono salvate in chiaro in Firestore, in una sezione (`credentials`) leggibile **solo dall'Admin**, e l'Admin le vede in Utenti (tasto Mostra). Chi ha accesso al progetto Firebase o all'account Admin può leggerle: usate password diverse da quelle usate altrove. Per gli utenti creati prima la password non è recuperabile: usare **Nuova password**. Ripubblica `firestore.rules` (nuova sezione `credentials`).

## Novità v1,12
- **Presenze protette:** in Allenamenti i pulsanti Pres./Ass. sono bloccati finché non premi **Modifica presenze**; le modifiche si confermano con **Salva** (o si scartano con **Annulla**).
- **Più allenamenti insieme (Admin):** si scelgono più giorni sul calendario e più categorie; l'app crea un allenamento per ogni giorno e categoria, saltando quelli già presenti.
- **Nuovi ruoli:** Presidente, Direttore Generale, Direttore Sportivo, con gli stessi permessi del Direttore (sola visualizzazione di tutte le categorie). **Ripubblica `firestore.rules`** (cambiano le regole sui ruoli).

## Novità v1,13
- **Statistiche:** le percentuali usano solo gli allenamenti già svolti (data odierna compresa). Toccando un atleta si apre il suo calendario mensile (settembre–maggio) con presenze (✓ verde), assenze (✗ rosso), non segnato (–) e allenamenti in programma.
- **Allenamenti:** elenco per mese da settembre a maggio, in ordine cronologico; il selettore dei giorni per l'Admin è limitato alla stagione settembre–maggio.
- **Anagrafica:** Allenatore, Collaboratore Tecnico e Dirigente possono aggiungere e modificare i giocatori della propria squadra (non eliminarli).
- **Calendario partite:** Direttore, Presidente, Direttore Generale e Direttore Sportivo hanno il pulsante "Modifica partite": scelgono la categoria e aggiungono/modificano le partite.
- **Richiesta Amichevoli** (Allenatore, Collaboratore, Dirigente): giorno dal–al e fascia oraria. Direzione e Admin le gestiscono da "Richieste amichevoli": *Conferma e inserisci partita* crea la partita (tipo Amichevole) nel calendario della categoria; *Annulla richiesta* la nega, con motivo facoltativo.
- **Notifiche:** badge sui pulsanti, finestra "Notifiche" all'ingresso in app e, se attivate dal pulsante in Home, avvisi del browser mentre l'app è aperta o in background. Non sono notifiche "push" ad app chiusa: richiederebbero Cloud Functions (piano Blaze, a pagamento).
- **Richiesta miglioramenti** (tutti): il testo lo legge solo l'Admin, che vede chi l'ha scritto e risponde; l'utente vede solo le proprie richieste e le risposte.
- **Regole:** ripubblica `firestore.rules` (nuove sezioni `requests` e `feedback`, permessi su `players`, `matches`, `birthdays`).

## Novità v1,14
- **Eliminare giocatori:** anche Allenatore, Collaboratore Tecnico e Dirigente possono eliminare i giocatori della propria squadra.
- **Convocazioni:** si sceglie la partita dal calendario della categoria, si preme **Compila**, si imposta per ogni atleta *Convocato* o *Non convocato* (solo per i Non convocati si può aggiungere *Infortunato* o *Prestito*) e si preme **Salva**. La convocazione resta salvata nell'app (si riapre e si modifica dalla stessa partita) e si scarica come immagine **JPG** con lo stesso layout del foglio Excel. Dove è disponibile compare anche **Condividi** (salvataggio su Foto/WhatsApp da telefono).
- Direttore, Direttore Generale, Direttore Sportivo, Presidente e Segreteria possono solo consultare le convocazioni.
- **Nuovo ruolo Segreteria:** stessi permessi del Direttore (vede tutte le categorie, modifica il calendario partite, gestisce le richieste di amichevoli).
- **Regole:** ripubblica `firestore.rules` (nuova sezione `convocations`, eliminazione giocatori per lo staff, ruolo `segreteria`).

## Novità v1,15 – Valutazioni
- Nuova sezione **Valutazioni** (Allenamento / Partita) con la scala: 4 Insufficiente, 5 Mediocre, 6 Sufficiente, 7 Buono, 8 Ottimo, 9 Eccellente.
- Attiva per ora solo per **Giovanissimi Under 14** (allenamenti e partite) e **Giovanissimi Under 15** (solo partite). Per attivarla su altre categorie bisogna aggiungerle in `RATE` (index.html) e nella funzione `rateOk` di `firestore.rules`.
- Allenamenti: si valutano solo gli atleti segnati *Presenti* e solo allenamenti già svolti (oggi compreso). Partite: solo dopo l'orario di inizio; se esiste la convocazione si valutano i convocati, altrimenti tutti i giocatori.
- Modificano: Allenatore, Collaboratore Tecnico, Dirigente (propria squadra) e Admin; gli altri ruoli consultano soltanto.
- Statistiche: media voto di ogni atleta, voto accanto a ogni allenamento in cui è stato presente, elenco dei voti delle partite.
- Il Backup ora include anche valutazioni e convocazioni.
- **Ripubblica `firestore.rules`** (nuova sezione `ratings`).

## Novità v1,18
- Nelle Valutazioni c'è anche **SV – Senza voto**: l'atleta risulta valutato ma il voto non entra nelle medie (le statistiche indicano quanti SV ci sono).

## Novità v1,19 – Risultati
- Nel **Calendario** di Direttore, Presidente, Direttore Generale, Direttore Sportivo e Segreteria c'è la tabella *Vittorie, pareggi e sconfitte* per ogni categoria (con totale e gol fatti-subiti), filtrabile per categoria e per tipo di partita. Le partite del calendario sono colorate: verde vinta, grigio pareggiata, rosso persa. Nella griglia mensile ogni partita è un pallino dello stesso colore (vuoto = da giocare). Un riepilogo della categoria è visibile anche all'Admin nella modifica partite.
- Contano solo le partite con il risultato inserito.

## Novità v1,20 – Distinta Esordienti Under 12
- Solo per **Esordienti Under 12** la convocazione usa il foglio ufficiale (CONVOCAZIONE UFFICIALE): titolo con anno sportivo, riga *Partita* con le due squadre, *Info Gara* (tipo gara e inizio partita), data, partenza, ritrovo, campo, tabella con tessera e maglia, esiti **Convocato / Non convocato / Rifiuto / Infortunio-Malattia**, piè di pagina. Le altre categorie restano con il foglio precedente.
- Mister, Mister in seconda e Accompagnatore Dirigente sono fissi come nel foglio e non si modificano.
- Numero di **tessera** e di **maglia** dei ragazzi si inseriscono in Anagrafica (o con l'import Excel: colonne *N tessera* e *Maglia*) e nella distinta non si toccano. Prima di salvare l'app chiede se si vogliono modificare i numeri di maglia: con *Sì* si cambiano solo per quella distinta (l'Anagrafica resta com'è), con *No* si salva subito.

## Novità v1,21 – Distinte (Under 15)
- Nuovo pulsante **Distinte**, visibile solo per la categoria **Giovanissimi Under 15** (agli staff di quella squadra; Admin e Direzione lo vedono scegliendo la categoria). Contiene **Distinte Campionato** (apre la lista di presentazione LND) e **Distinte Coppa Brescia**.
- I link si cambiano da **Impostazioni → Link Distinte** (solo Admin), senza ricaricare l'app: il link della Coppa Brescia va inserito lì.

## Novità v1,22 – Distinte per tutti, richieste amichevoli
- Il pulsante **Distinte** è visibile a tutti. Contiene **Distinte Campionato** e **Distinte Coppa Brescia**; per **Prima Squadra, Juniores e Giovanissimi Under 14** c'è solo il Campionato.
- Tutti i link partono **vuoti**. Solo l'Admin li inserisce da **Impostazioni → Link Distinte**, categoria per categoria (✓ = link inserito). Senza link il pulsante avvisa che non è ancora impostato.
- Il pulsante **Richieste amichevoli** (conferma/annulla) resta solo a Direttore e Admin: Presidente, Direttore Generale, Direttore Sportivo e Segreteria non lo vedono più e non ricevono più le relative notifiche. **Ripubblica `firestore.rules`.**

## Novità v1,23 – Iscrizione e pulizia utenti
- **Iscrizione:** dalla schermata di accesso, *Non hai un account? Iscriviti*. Si sceglie **Genitore / Giocatore / Staff**, nome e cognome, nome utente, password e categoria (per lo Staff anche il ruolo richiesto). La richiesta **non dà accesso subito**: l'Admin la vede in *Utenti → Richieste di iscrizione* (con numero rosso e avviso all'ingresso), può cambiare ruolo e categoria e poi **Approva** o **Rifiuta**. Resta quindi solo l'Admin a decidere chi entra e con quale ruolo.
- **Genitore e Giocatore:** vedono soltanto Calendario, Convocazioni (della propria categoria) e Richiesta miglioramenti. Non vedono Anagrafica, telefoni, statistiche, valutazioni, compleanni né Distinte.
- **Elimina tutti gli utenti (tranne l'Admin):** pulsante in fondo alla pagina Utenti, con doppia conferma (scrivere ELIMINA). Le voci in Firebase → Authentication non si possono cancellare dall'app: si selezionano e si eliminano a mano, lasciando l'Admin.
- **Ripubblica `firestore.rules`** (nuova sezione `signups`, nuovi ruoli).

## Novità v1,24 – Ritardo
- In **Allenamenti** ogni atleta ha tre scelte: **Presente**, **Ritardo**, **Assente**. *Ritardo* = presente ma arrivato in ritardo: conta come presenza (percentuali, valutazioni) e viene contato a parte.
- **Statistiche:** nuovo riquadro **Ritardi** per ogni atleta; nel calendario dell'atleta i giorni di ritardo sono segnati con **R** (giallo) e il riepilogo del mese mostra presenze, ritardi e assenze. L'elenco degli allenamenti mostra quanti ragazzi sono arrivati in ritardo.

## Novità v1,25
- **Segreteria:** vede l'Anagrafica di tutte le categorie (sola consultazione) e la scarica in **PDF** (una categoria o tutte).
- **Aggiungi a schermata Home:** pulsante in Home e nella schermata di accesso. Dove il telefono lo permette crea subito la scorciatoia, altrimenti mostra le istruzioni passo passo per iPhone/Android/computer.
- **Visita medica** (Anagrafica, tutti i giocatori): data + file PDF o JPG (le foto sono ridotte in automatico, i PDF fino a 2,5 MB). Vale **un anno**. Pulsante **Rinnova** (chiede la data in cui è stata fatta; il file nuovo è facoltativo) e storico delle visite precedenti.
- **Avvisi di scadenza:** a 45 giorni (un mese e mezzo), 30 giorni (un mese), 15 giorni e quando è **scaduta**, a Admin, Segreteria e staff della categoria: finestra *Notifiche* all'ingresso e numero rosso sul pulsante Anagrafica (conta tutte le visite in scadenza o scadute finché non si rinnovano).
- I file delle visite stanno in Firestore (sezione `medfiles`), leggibili solo da Admin, Segreteria e staff della categoria. Il Backup contiene le date ma **non** i file. **Ripubblica `firestore.rules`.**

## Novità v1,26
- Il **Direttore** ha il pulsante **Visite mediche**: per ogni categoria vede lo stato di ogni giocatore (valida, in scadenza, scaduta, senza visita), può scaricare i file e riceve gli stessi avvisi di scadenza. Sola consultazione (non rinnova). Non vede l'Anagrafica completa con i telefoni. **Ripubblica `firestore.rules`.**

## Novità v1,27 – Nuove categorie
- Aggiunte le categorie **Pulcini 2016/17**, **Pulcini 2018**, **Pulcini 2019** e **Pulcini 2020/21/22** (ora le categorie sono 11). Compaiono in tutti i menù: scelta categoria, creazione utenti, iscrizioni, calendario, Anagrafica, import Excel (colonna *Categoria*), link Distinte.
- Per le nuove categorie valgono le impostazioni standard: convocazione con il foglio generico, Distinte Campionato e Coppa Brescia, nessuna valutazione (attive solo per Under 14 e Under 15). Per cambiare uno di questi punti basta chiedere. Le regole di Firebase non cambiano.

## Novità v1,28 – Social Media Manager e Post Instagram
- Nuovo ruolo **Social Media Manager**: vede tutto il calendario e i risultati di tutte le categorie, **modifica solo i risultati** delle partite (gol), consulta l'anagrafica di tutte le categorie (senza telefoni, tessere e visite mediche) e può inviare *Richiesta miglioramenti*. Non vede allenamenti, statistiche, convocazioni né distinte.
- Sezione **Post Instagram → Risultati settore giovanile**: sceglie il weekend (sabato-domenica, modificabile) e l'app compila le due immagini con squadra casa, squadra ospite, risultato e competizione. Per ogni categoria si può scegliere *Partita del calendario*, *Fine campionato* (verde, senza squadre), *Rinviata* (RIV rossa) o *Sospesa* (rossa). I risultati si possono correggere dalla stessa pagina. Le immagini si scaricano in JPG (1080x1350) o si condividono dal telefono. La sezione è visibile anche all'Admin.
- Corrispondenza categorie: Juniores, Allievi Under 16 = Allievi 2011, Giovanissimi Under 15 = 2012, Giovanissimi Under 14 = 2013, Esordienti Under 13 = 2014, Esordienti Under 12 = 2015, Pulcini 2016/17, Pulcini 2018 (nella grafica "Primi Calci 2018") e Pulcini 2019 ("Primi Calci 2019").
- File nuovi da caricare: `post-base-1.jpg`, `post-base-2.jpg` (le tue grafiche senza i testi segnaposto) e `font-chakra-700.woff2` (carattere dei testi). **Ripubblica `firestore.rules`.**
