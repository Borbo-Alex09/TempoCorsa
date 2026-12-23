# TempoCorsa

**Registra, misura e archivia i tempi delle tue corse.**

TempoCorsa è una Progressive Web App (PWA) pensata per cronometrare e tenere traccia dei tempi di percorrenza di linee e percorsi di trasporto pubblico.

Permette di creare le proprie linee, inserire fermate personalizzate, configurare gli orari programmati delle corse e registrare gli orari di passaggio effettivi alle singole fermate, calcolando automaticamente i tempi trascorsi e gli eventuali anticipi o ritardi rispetto alla programmazione.

L'applicazione è progettata per essere utilizzata anche **offline**, senza necessità di una connessione Internet durante la registrazione delle corse.

## Funzionalità principali

- **Gestione delle linee:** crea, modifica ed elimina le tue linee, assegnando loro un nome e una descrizione.
- **Gestione delle corse:** inserisci più corse per ogni linea, personalizzandone il nome e le informazioni.
- **Fermata di partenza:** visualizza direttamente nell'elenco delle corse la prima fermata di ciascun percorso, per distinguere facilmente corse con lo stesso nome e descrizione ma con punti di partenza differenti.
- **Fermate personalizzate:** aggiungi e modifica le fermate nell'ordine desiderato.
- **Gestione degli orari programmati:** associa a ogni corsa uno o più orari di partenza, ciascuno con una tabella indipendente degli orari di passaggio previsti per tutte le fermate.
- **Associazione degli orari alle fermate:** gli orari programmati rimangono associati alle rispettive fermate anche quando queste vengono aggiunte, spostate o eliminate.
- **Classificazione delle partenze:** assegna a ogni singola partenza una categoria di servizio: SCO (scolastico), VSCO (extrascolastico), FEST (festivo) oppure FER (feriale valido sia in periodo scolastico sia extrascolastico).
- **Filtro per tipo di giornata:** seleziona la giornata di riferimento tra SCO, VSCO e FEST per visualizzare le partenze compatibili con il servizio desiderato.
- **Selezione persistente della giornata:** il tipo di giornata selezionato viene salvato sul dispositivo e mantenuto anche dopo aver chiuso e riaperto l'applicazione.
- **Gestione indipendente delle categorie:** puoi aggiungere o modificare una partenza di qualsiasi categoria, indipendentemente dal filtro attualmente selezionato.
- **Visualizzazione delle partenze compatibili:** una corsa viene mostrata quando contiene almeno una partenza valida per il tipo di giornata selezionato. All'interno della corsa vengono visualizzate solamente le partenze compatibili.
- **Selezione dell'orario di partenza:** scegli l'orario programmato al momento dell'avvio della registrazione. Se è disponibile un solo orario, viene selezionato automaticamente.
- **Cronometraggio:** avvia una corsa e registra il passaggio a ogni fermata.
- **Calcolo automatico dei tempi:** visualizza il tempo trascorso dalla fermata precedente e dall'inizio della corsa.
- **Monitoraggio di anticipi e ritardi:** confronta automaticamente l'orario di passaggio effettivo con quello programmato, mostrando lo scostamento in minuti (ad esempio `+10'` per un ritardo di 10 minuti e `-3'` per un anticipo di 3 minuti).
- **Visualizzazione degli scostamenti:** anticipi e ritardi sono riportati in una posizione dedicata, allineata a destra rispetto all'elenco delle fermate, indipendentemente dalla lunghezza del nome della fermata.
- **Indicatori cromatici:** i ritardi sono evidenziati in rosso, gli anticipi in verde e gli orari puntuali in grigio. La stessa distinzione è applicata anche nei PDF.
- **Partenza da una fermata intermedia:** puoi iniziare la registrazione anche da una fermata diversa dal capolinea.
- **Gestione delle fermate saltate:** puoi avanzare manualmente alla fermata successiva senza azzerare il cronometro.
- **Archivio delle corse:** conserva le corse terminate e consulta successivamente i dati registrati, compresi gli orari programmati ed effettivi e i relativi scostamenti.
- **Informazioni aggiuntive:** associa a ogni registrazione informazioni come veicolo, veletta e annotazioni.
- **Esportazione PDF:** genera un riepilogo della corsa con i dati principali, la tabella delle fermate, gli orari programmati, gli orari effettivi e gli eventuali anticipi o ritardi.
- **Backup dei dati:** esporta i dati dell'applicazione in formato JSON.

## Come funziona

1. **Crea una linea**, assegnandole un codice o un nome e, se necessario, una descrizione del percorso.
2. **Inserisci una o più corse** associate alla linea.
3. **Aggiungi le fermate** nell'ordine in cui vengono percorse.
4. **Configura gli orari programmati**, inserendo uno o più orari di partenza e specificando, per ciascuno, gli orari di passaggio previsti alle singole fermate.
5. **Assegna una categoria a ogni partenza**, scegliendo tra SCO, VSCO, FEST e FER.
6. **Seleziona il tipo di giornata** desiderato: SCO, VSCO oppure FEST. TempoCorsa mostrerà automaticamente le partenze compatibili.
7. **Avvia una registrazione**, scegliendo l'orario di partenza programmato e indicando se partire dal capolinea oppure da una fermata intermedia.
8. **Registra le fermate** durante il percorso: TempoCorsa calcolerà automaticamente gli intervalli di tempo e confronterà gli orari effettivi con quelli programmati.
9. **Termina la corsa** e ritrova tutti i dati nell'archivio, dove potrai consultare le informazioni ed esportare un PDF.

## Cronologia delle versioni

### V8 – Introduzione delle categorie di servizio

La versione 8 introduce la classificazione delle singole partenze in base alla tipologia di servizio e un sistema di filtraggio delle corse in funzione del tipo di giornata.

- Introduzione delle categorie SCO (scolastico), VSCO (extrascolastico), FEST (festivo) e FER (feriale valido sia in periodo scolastico sia extrascolastico).
- Possibilità di assegnare una categoria indipendente a ogni singola partenza, senza vincolare l'intera corsa a un unico tipo di servizio.
- Introduzione del selettore del tipo di giornata, con le opzioni SCO, VSCO e FEST.
- Visualizzazione automatica delle partenze compatibili con la giornata selezionata:
  - **SCO:** partenze SCO e FER.
  - **VSCO:** partenze VSCO e FER.
  - **FEST:** partenze FEST.
- Possibilità di aggiungere partenze appartenenti a categorie differenti indipendentemente dalla giornata attualmente selezionata.
- Memorizzazione della giornata selezionata sul dispositivo, mantenendo l'impostazione anche dopo la chiusura dell'applicazione.
- Mantenimento dell'archivio delle registrazioni indipendentemente dal filtro attivo.
- Compatibilità con i dati delle versioni precedenti: le partenze già presenti vengono considerate di tipo FER, così da rimanere disponibili sia in periodo scolastico sia extrascolastico.

### V7 – Miglioramenti alla gestione delle corse e degli orari

La versione 7 introduce una serie di miglioramenti alla gestione delle corse e alla visualizzazione degli scostamenti rispetto agli orari programmati.

- Aggiunta della fermata di partenza nell'elenco delle corse, per identificare immediatamente il punto di origine di ciascun percorso.
- Miglioramento della visualizzazione di anticipi e ritardi, ora allineati in una colonna dedicata in fondo all'elenco delle fermate.
- Introduzione degli indicatori cromatici: ritardi in rosso, anticipi in verde e puntualità in grigio.
- Applicazione della distinzione cromatica anche nei PDF esportati.
- Correzione dell'associazione degli orari programmati alle fermate, evitando che l'inserimento, lo spostamento o l'eliminazione di una fermata modifichi erroneamente gli orari delle altre.
- Miglioramenti generali alla leggibilità e alla gestione delle corse.

### V6 – Introduzione degli orari programmati

La versione 6 introduce la gestione degli orari programmati e il confronto automatico con gli orari effettivi registrati durante il percorso.

- Possibilità di configurare più orari di partenza per ogni corsa.
- Tabelle indipendenti degli orari programmati per ciascuna partenza.
- Selezione automatica dell'orario quando ne è disponibile uno solo.
- Confronto tra orari programmati ed effettivi.
- Calcolo automatico degli anticipi e dei ritardi.
- Archiviazione degli orari programmati, effettivi e dei relativi scostamenti.
- Aggiornamento dell'esportazione PDF con le informazioni sugli orari programmati e sugli scostamenti.

## Installazione e utilizzo

TempoCorsa è una Progressive Web App: non richiede un'installazione tradizionale e può essere utilizzata direttamente dal browser.

È possibile anche aggiungerla alla schermata Home del proprio dispositivo, per utilizzarla in modo simile a un'applicazione installata.

**Applicazione:** [Apri TempoCorsa](https://borbo-alex09.github.io/TempoCorsa/)

## Utilizzo offline e conservazione dei dati

TempoCorsa è progettata per funzionare anche senza connessione Internet, grazie alle funzionalità PWA e alla memorizzazione locale dei dati.

Le linee, le corse, gli orari programmati e le registrazioni vengono conservati sul dispositivo, nel browser utilizzato.

I dati non vengono sincronizzati automaticamente con un server o con altri dispositivi.

> **Attenzione:** la cancellazione dei dati del browser o dello spazio di archiviazione del sito può comportare la perdita delle registrazioni. È consigliabile effettuare periodicamente un backup tramite l'apposita funzione di esportazione JSON.

## A chi è rivolta?

TempoCorsa è pensata per chi desidera raccogliere dati sui tempi di percorrenza dei mezzi pubblici, effettuare rilevazioni durante i viaggi, confrontare i tempi effettivi con quelli programmati e conservare uno storico delle proprie registrazioni.

Può essere utilizzata, ad esempio, da appassionati di trasporto pubblico, conducenti e persone interessate ad analizzare la puntualità e i tempi effettivi di percorrenza.

## Tecnologie

- HTML
- CSS
- JavaScript
- Progressive Web App (PWA)
- Service Worker
- Local Storage

## Autore

**Borboni Alex**

TempoCorsa · Copyright 2026

---

*TempoCorsa è un progetto indipendente. Non è un servizio ufficiale di aziende di trasporto pubblico e non fornisce orari programmati, informazioni in tempo reale o indicazioni di viaggio. Gli orari programmati devono essere inseriti manualmente dall'utente.*
