# TempoCorsa

**Registra, misura e archivia i tempi delle tue corse.**

TempoCorsa è una Progressive Web App (PWA) pensata per cronometrare e tenere traccia dei tempi di percorrenza di linee e percorsi di trasporto pubblico.

Permette di creare le proprie linee, inserire fermate personalizzate, avviare una corsa e registrare gli orari di passaggio alle singole fermate, calcolando automaticamente i tempi trascorsi.

L'applicazione è progettata per essere utilizzata anche **offline**, senza necessità di una connessione Internet durante la registrazione delle corse.

## Funzionalità principali

- **Gestione delle linee:** crea, modifica ed elimina le tue linee, assegnando loro un nome e una descrizione.
- **Gestione delle corse:** inserisci più corse per ogni linea, personalizzandone il nome e le informazioni.
- **Fermate personalizzate:** aggiungi e modifica le fermate nell'ordine desiderato.
- **Cronometraggio:** avvia una corsa e registra il passaggio a ogni fermata.
- **Calcolo automatico dei tempi:** visualizza il tempo trascorso dalla fermata precedente e dall'inizio della corsa.
- **Partenza da una fermata intermedia:** puoi iniziare la registrazione anche da una fermata diversa dal capolinea.
- **Gestione delle fermate saltate:** puoi avanzare manualmente alla fermata successiva senza azzerare il cronometro.
- **Archivio delle corse:** conserva le corse terminate e consulta successivamente i dati registrati.
- **Informazioni aggiuntive:** associa a ogni registrazione informazioni come veicolo, veletta e annotazioni.
- **Esportazione PDF:** genera un riepilogo della corsa con i dati principali e la tabella delle fermate.
- **Backup dei dati:** esporta i dati dell'applicazione in formato JSON.

## Come funziona

1. **Crea una linea**, assegnandole un codice o un nome e, se necessario, una descrizione del percorso.
2. **Inserisci una o più corse** associate alla linea.
3. **Aggiungi le fermate** nell'ordine in cui vengono percorse.
4. **Avvia una registrazione**, scegliendo se partire dal capolinea oppure da una fermata intermedia.
5. **Registra le fermate** durante il percorso: TempoCorsa calcolerà automaticamente gli intervalli di tempo.
6. **Termina la corsa** e ritrova tutti i dati nell'archivio, dove potrai consultare le informazioni ed esportare un PDF.

## Installazione e utilizzo

TempoCorsa è una Progressive Web App: non richiede un'installazione tradizionale e può essere utilizzata direttamente dal browser.

È possibile anche aggiungerla alla schermata Home del proprio dispositivo, per utilizzarla in modo simile a un'applicazione installata.

**Applicazione:** [Apri TempoCorsa](https://borbo-alex09.github.io/TempoCorsa/)

## Utilizzo offline e conservazione dei dati

TempoCorsa è progettata per funzionare anche senza connessione Internet, grazie alle funzionalità PWA e alla memorizzazione locale dei dati.

Le linee, le corse e le registrazioni vengono conservate sul dispositivo, nel browser utilizzato.

I dati non vengono sincronizzati automaticamente con un server o con altri dispositivi.

> **Attenzione:** la cancellazione dei dati del browser o dello spazio di archiviazione del sito può comportare la perdita delle registrazioni. È consigliabile effettuare periodicamente un backup tramite l'apposita funzione di esportazione JSON.

## A chi è rivolta?

TempoCorsa è pensata per chi desidera raccogliere dati sui tempi di percorrenza dei mezzi pubblici, effettuare rilevazioni durante i viaggi e conservare uno storico delle proprie registrazioni.

Può essere utilizzata, ad esempio, da appassionati di trasporto pubblico, conducenti e persone interessate ad analizzare i tempi effettivi di percorrenza.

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

*TempoCorsa è un progetto indipendente. Non è un servizio ufficiale di aziende di trasporto pubblico e non fornisce orari programmati, informazioni in tempo reale o indicazioni di viaggio.*
