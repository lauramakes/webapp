
# AI Sostegno

**AI Sostegno** è un'applicazione web pensata per i docenti di sostegno della scuola italiana. Permette di preparare rapidamente un **profilo educativo anonimizzato** dello studente (basato su modello bio-psico-sociale **ICF** e principi **UDL 3.0**) da copiare o scaricare in formato `.txt` per l'utilizzo sicuro con assistenti di Intelligenza Artificiale (chatbot e Notebook).

---

## A cosa serve

Quando si utilizza un'IA generativa per adattare testi, creare mappe concettuali o progettare attività inclusive, è necessario fornire il contesto didattico dell'alunno senza però esporre dati personali, scolastici o sanitari.

**AI Sostegno** guida il docente nella costruzione di un blocco di contesto standardizzato e riutilizzabile che:
1. Descrive **punti di forza, funzionamento e facilitatori** in ottica pedagogica.
2. **Rileva e rimuove automaticamente** eventuali dati identificativi o termini clinici inseriti per errore.
3. Integra direttamente nel testo generato le **istruzioni metodologiche e normative** a cui l'IA deve attenersi.

---

## Funzionalità principali

* **Elaborazione 100% locale (Privacy by Design):** L'app gira interamente nel browser dell'utente. Nessun dato inserito viene inviato a server esterni o utilizzato per l'addestramento di modelli.
* **Struttura calibrata sul PEI (Legge 104/1992 e D.Lgs. 66/2017):**
  * **Sezione 1:** Ordine/grado scolastico e percorso curricolare del PEI (obiettivi minimi/riconducibili alla classe, programmazione personalizzata/differenziata, percorsi equipollenti D.Lgs. 62/2017, PEI Infanzia).
  * **Sezione 2:** Punti di forza, canali sensoriali preferenziali e interessi (UDL 3.0).
  * **Sezione 3:** Funzionamento, attività e partecipazione osservati (base ICF).
  * **Sezione 4:** Risorse di supporto umano presenti nell'ora di lezione (presenza/assenza in compresenza del docente di sostegno e dell'ASACOM) e facilitatori/adattamenti del PEI.
  * **Sezione 5 (Opzionale):** Disciplina, tipologia di materiale e argomento/obiettivo della lezione del giorno.
* **Filtro Privacy & Conversione Clinico &rarr; ICF:**
  * Individua nomi propri italiani, date anagrafiche, codici fiscali e denominazioni di istituti scolastici (**GDPR Art. 5**).
  * Riconosce diagnosi cliniche, codici ICD-10 (`F84`, `F90`, `F81`, `F70`, ecc.) e riferimenti a farmaci (**GDPR Art. 9**), proponendo la traduzione in descrittori funzionali ICF.
  * Blocca richieste non conformi all'**AI Act** (valutazione sommativa automatizzata e riconoscimento delle emozioni).
* **Istruzioni di sicurezza integrate nel prompt:** Il blocco generato istruisce l'IA affinché, qualora nel prompt successivo compaiano per svista nomi reali o diagnosi, li anonimizzi automaticamente e **avvisi esplicitamente il docente** all'inizio della risposta.
* **Archivio locale nel browser (`localStorage`):** Consente di salvare, rinominare, eliminare, esportare su file e importare da file più profili associati a un codice anonimo (es. *Studente A - 2ª Media*).
* **Esportazione immediata:** Permette sia di copiare il blocco negli appunti con un clic, sia di scaricarlo come file `.txt` pronto per essere caricato come fonte nei Notebook o allegato in chat.
* **Accessibilità:** Include il pulsante **Alta Leggibilità** per attivare il font *Atkinson Hyperlegible*.

---

## Come si usa

1. **Apri l'applicazione:** Avvia il file `prompt_sicuro_sostegno.html` in qualsiasi browser moderno (funziona anche offline).
2. **Compila il profilo:** Seleziona il grado scolastico, il percorso PEI e aggiungi i descrittori (puoi aiutarti con i pulsanti rapidi o partire da uno dei modelli precompilati).
3. **Verifica l'anonimato:** Se compare l'avviso rosso di rilevamento dati sensibili o clinici, clicca su **"Anonimizza e Converti in Linguaggio ICF"**.
4. **Esporta e utilizza con l'IA:**
   * Clicca su **"Copia Profilo"** e incollalo all'inizio della chat (o nelle istruzioni personalizzate dell'assistente IA) prima di chiedere l'adattamento didattico;
   * *oppure* clicca su **"Scarica .txt"** e carica il file come fonte/allegato nel tuo Notebook o chatbot.

---

## Riferimenti normativi e metodologici

* **Legge 5 febbraio 1992, n. 104** e **D.Lgs. 13 aprile 2017, n. 66** (inclusione scolastica e PEI su base bio-psico-sociale ICF).
* **Linee Guida UDL 3.0** (*Universal Design for Learning*).
* **Regolamento (UE) 2016/679 (GDPR)**, in particolare art. 5 (minimizzazione dei dati) e art. 9 (trattamento di categorie particolari di dati personali).
* **Regolamento (UE) 2024/1689 (AI Act)**, art. 5 (pratiche vietate, tra cui il riconoscimento delle emozioni in ambito educativo) e Allegato III (sistemi ad alto rischio nell'istruzione).
* **Linee guida MIM per l'introduzione dell'Intelligenza Artificiale nelle Istituzioni scolastiche (2025)** (sorveglianza umana e centralità del docente).
