# Taskuri Economii personale (ordine practica, v2)

Nota:
- Respectam AI/RULES.md.
- Useri + gospodarii raman neschimbate.
- Ordinea minimizeaza rework, mai ales pe fluxul de imagini/atasamente/OCR.
- Regula de executie:
  - W1/W3 fac schema + API inainte de integrarea finala W2.
  - W2 poate face UI skeleton in paralel, dar integrarea se face doar dupa ce W1 confirma endpoint-urile.
  - W3 ruleaza QA dupa ce W1/W2 raporteaza done.

---

# RUN H01 - HUB + sub-pagini (structura)

## Scop
economii.html devine hub curat, cu sub-pagini clare.

## Dependente
- Niciuna.

## Scope
- W2: project/economii.html, project/economii-*.html, project/css/economii.css, project/css/economii-pages.css, project/js/economii-nav.js
- W1: suport minim doar daca lipsesc endpoint-uri KPI
- W3: QA

## TASKS
### [W2 FRONTEND]
- T1: Hub + carduri navigare (Tranzactii/Bugete/Obiective/Rapoarte).
- T2: Sub-pagini placeholder functionale.
- T3: Navigare secundara (dropdown/tabs).
- Done when: navigarea functioneaza pe desktop + mobil, fara 404.

### [W3 DB/QA]
- QA: link-uri, responsive, fallback-uri.

---

# RUN H02 - Pagina Setari (in dropdown profil)

## Scop
O pagina dedicata pentru setari financiare + media storage policy.

## Dependente
- H01 (nav dropdown stabil).

## Scope
- W2: project/settings.html, project/js/settings.js, project/css/settings.css, project/js/navbar-loader.js, project/js/i18n.js
- W1: backend/main.py (endpoint GET/PATCH setari media user/household)
- W3: QA

## TASKS
### [W1 BACKEND]
- T1: Endpoint pentru preferinte storage media (provider preferat + policy OCR).
- Done when: GET/PATCH `/me/media-settings` returneaza si persista valori valide.

### [W2 FRONTEND]
- T1: Adauga pagina "Setari" in dropdown profil/deconectare.
- T2: Sectiune "Media & Atasamente" cu optiuni provider.
- Done when: UI afiseaza/persista setari prin endpointurile W1.

### [W3 DB/QA]
- QA: persistenta setari + permisiuni.

---

# RUN H03 - Storage abstraction (3 provideri)

## Scop
Integrare profesionista pentru imagini, fara lock-in.

## Dependente
- H02 (pagina Setari).

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/media_files.sql (nou), backend/services/media_storage/*
- W2: project/js/settings.js, project/js/economii.js
- W3: backend/sql/** + QA

## Cerinte
- Provider 1: imgbb (public) - recomandat doar pentru avatar/profil.
- Provider 2: Google Drive (privat, user-owned) - recomandat pentru atasamente financiare.
- Provider 3: App-managed storage (intern) - pregatit pentru monetizare ulterioara.
- In DB stocam referinte/metadata, nu binary (exceptie doar pentru provider intern cand va fi activ).

## TASKS
### [W1 BACKEND]
- T1: Interface comuna `StorageProvider` + 3 adaptori.
- T2: Tabel metadata fisiere (provider, external_id, owner, status, size, checksum, ocr_status).
- T3: Feature flag pentru provider intern (disabled by default).
- Done when: register/list/delete metadata functioneaza pentru imgbb; gdrive/internal = stub + flag.

### [W2 FRONTEND]
- T1: UI selector provider in Settings.
- T2: Mesaje clare pentru risc "public" la imgbb.
- Done when: selectarea providerului se salveaza in setarile userului.

### [W3 DB/QA]
- QA: upload/read/delete metadata per provider.

---

# RUN H04 - Atasamente + Document AI pipeline (AI-first, OCR-fallback)

## Scop
Extragere inteligenta de date din documente, cu confirmare umana.

## Dependente
- H03 (storage abstraction + media_files).

## Scope
- W1: backend/main.py, backend/services/document_ai/*, backend/services/ocr/*, backend/workers/*
- W2: project/economii-tranzactii.html, project/js/economii.js, project/js/i18n.js
- W3: QA

## Cerinte
- Pipeline: AI-first, OCR-fallback.
- AI extrage structurat (JSON): merchant, data, total, valuta, TVA, nr document, categorie sugerata.
- Prag de incredere:
  - confidence >= prag => propunere "ready_for_review"
  - confidence sub prag => fallback OCR + normalizare AI
- "Marcheaza ca verificata" pentru extract.
- Preview imagini (fara download obligatoriu).
- Cautare in text extras (AI/OCR).
- Pentru imagini folosite doar la OCR:
  - preferat: procesare temporara fara stocare permanenta,
  - fallback: stergere automata dupa procesare.
- Limita spatiu per user (ex: 100MB) aplicata doar providerului intern.
- Nimic nu se posteaza automat in tranzactii fara confirmare user.

## TASKS
### [W1 BACKEND]
- T1: Endpoint extractie document (AI-first): `POST /media/files/{id}/extract`.
- T2: Endpoint confirmare extract: `POST /media/extractions/{id}/confirm`.
- T3: Persista metadata + rezultate extrase + confidence + sursa (ai|ocr_fallback).
- T4: OCR fallback adapter (provider-agnostic) doar daca AI extraction e insuficienta.
- Done when: extract + confirm creeaza tranzactie doar la confirmare.

### [W2 FRONTEND]
- T1: UI preview + status extractie + confidence badge.
- T2: Ecran de review/confirmare campuri extrase.
- T3: Actiune "Marcheaza ca verificata".
- Done when: user poate confirma/edita si crea tranzactie.

### [W3 DB/QA]
- QA: verificare end-to-end AI-first + fallback + confirmare umana.

---

# RUN H05 - Conturi & transferuri (MVP)

## Scop
Conturi de baza + transferuri corecte.

## Dependente
- Niciuna.

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/finance_accounts.sql
- W2: project/economii-*.html, project/js/economii.js, project/js/i18n.js
- W3: backend/sql/** + QA

## TASKS
### [W1 BACKEND]
- T1: finance_accounts + CRUD.
- T2: transferuri cu validare fonduri suficiente.
- T3: tipuri predefinite conturi (numerar/cont curent/cont economii/card credit).
- T4: soft delete/archivare conturi.
- Done when: transfer blocat la fonduri insuficiente; conturi arhivate nu apar implicit.

### [W2 FRONTEND]
- T1: UI conturi + transfer.
- Done when: creare/transfer/archivare functioneaza end-to-end.

### [W3 DB/QA]
- QA: validare solduri/transfer/archivare.

---

# RUN H06 - Tranzactii: filtre avansate + UX

## Scop
Tranzactii usor de folosit la volum mare.

## Dependente
- H05 (conturi) pentru filtrul pe cont.

## Scope
- W2: project/economii-tranzactii.html, project/js/economii.js, project/css/economii.css, project/js/i18n.js
- W1: backend/main.py (daca apar filtre noi API)
- W3: QA

## TASKS
### [W2 FRONTEND]
- T1: filtre avansate (suma, categorie, subcategorie, cont).
- T2: smart search in lista.
- T3: quick actions (duplicare/editare in masa - incremental).
- Done when: filtrele sunt combinabile si nu rup paginarea.

### [W1 BACKEND]
- T1: extindere /finance/overview daca filtrele cer backend.
- Done when: API suporta parametrii noi (daca sunt necesari).

---

# RUN H07 - Import/Export (localizat)

## Scop
Import/export stabil, in limba userului.

## Dependente
- H01 (hub/sub-page) sau pagina import separata existenta.

## Scope
- W1: backend/main.py
- W2: project/economii-import.html, project/js/economii-import.js, project/js/i18n.js
- W3: QA

## TASKS
### [W1 BACKEND]
- T1: import CSV (template clar).
- T2: export CSV/PDF.
- Done when: import partial valid + export filtrat functioneaza.

### [W2 FRONTEND]
- T1: UI import/export + preview.
- T2: texte/formate in limba userului.
- Done when: raport import afisat corect + export descarcat.

---

# RUN H08 - Recurente

## Scop
Automatizare plati periodice.

## Dependente
- Niciuna (dar tranzactii manuale trebuie sa existe).

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/recurring_transactions.sql
- W2: project/economii-recurente.html, project/js/economii-recurente.js, project/js/i18n.js
- W3: backend/sql/** + QA

## TASKS
### [W1 BACKEND]
- T1: CRUD recurente + generator tranzactii.
- T2: alerta cu 3 zile inainte ("In 3 zile se va genera plata pentru X").
- Done when: generatorul creeaza tranzactii in intervalul cerut.

---

# RUN H09 - Bugete (MVP)

## Dependente
- H06 (filtre) optional, dar nu obligatoriu.

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/finance_budgets.sql
- W2: project/economii-bugete.html, project/js/economii-bugete.js, project/js/i18n.js
- W3: QA

---

# RUN H10 - Obiective (Goals)

## Dependente
- Niciuna.

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/savings_goals.sql
- W2: project/economii-obiective.html, project/js/economii-obiective.js, project/js/i18n.js
- W3: QA

---

# RUN H11 - Rapoarte (MVP)

## Dependente
- H05 (conturi) + H06 (filtre) recomandat pentru date curate.

## Scope
- W1: backend/main.py
- W2: project/economii-rapoarte.html, project/js/economii-rapoarte.js, project/js/i18n.js
- W3: QA

## Rapoarte standard
- Venituri vs Cheltuieli (lunar)
- Top 5 categorii cheltuieli
- Evolutie economii (6 luni)
- Comparativ luna curenta vs medie

---

# RUN H10.5 - Conversie valuta (afisare + rate zilnice)

## Scop
Conversie automata a sumelor in moneda gospodăriei (default ON), cu rata din ziua tranzactiei si afisare curs in UI.

## Dependente
- H09 (bugete) recomandat, H11 (rapoarte) va consuma conversia.

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/fx_rates.sql, backend/services/fx_rates/*
- W2: project/js/economii.js, project/js/economii-bugete.js, project/js/economii-rapoarte.js, project/js/i18n.js
- W3: backend/sql/** + QA

## Cerinte
- Default: conversie ON.
- Rata folosita: rata din ziua tranzactiei (fallback la ultima rata disponibila).
- UI afiseaza explicit cursul: "1 EUR = 5.09 RON (data)".
- User poate comuta intre:
  - conversie reala
  - doar schimbare simbol (fara conversie).

## TASKS
### [W1 BACKEND]
- T1: Tabel `fx_rates` (base, quote, rate, rate_date, source, created_at).
- T2: Service care obtine ratele dintr-un API extern (config prin env).
- T3: Endpointuri:
  - `GET /fx/rates?base=EUR&quote=RON&date=YYYY-MM-DD`
  - `POST /fx/refresh` (admin/cron) pentru cache.
- T4: Extinde household_settings cu `currency_display_mode` (convert|native).
- T5: Asigura fallback: daca nu exista rata, foloseste 1:1 si afiseaza warning.

### [W2 FRONTEND]
- T1: Afiseaza rata in Economii (header/subheader): "1 EUR = X RON (data)".
- T2: Apply conversie la sumele din lista/statistici/rapoarte cand mode=convert.
- T3: Toggle UI pentru mod conversie (convert/native) in setari gospodarie.

### [W3 DB/QA]
- QA: conversie corecta pe o tranzactie EUR -> RON la rata din data respectiva.
- QA: fallback la ultima rata + fallback 1:1 daca API esueaza.
- QA: toggle convert/native schimba doar afisarea.

---

# RUN H12 - Reguli (if-then) + cron

## Dependente
- H05 (conturi) si H06 (filtre) recomandat.

## Scope
- W1: backend/models.py, backend/main.py
- W2: project/economii-reguli.html, project/js/economii-reguli.js
- W3: QA

## Exemple predefinite
- Daca furnizor = "ENEL", categoria = "Utilitati"
- Daca suma > 1000 RON, tag = "cheltuiala mare"
- Daca descriere contine "salariu", este venit

---

# RUN H13 - AI (pilot, optional)

## Dependente
- H04 (extractii) recomandat.

## Scope
- W1: backend/main.py
- W2: project/economii-ai.html
- W3: QA

## Cerinte
- Chatbot financiar limitat (fara conexiuni externe riscante).
- Sugestii de categorizare (doar sugestii, fara auto-categorizare).
- Smart search semantic peste tranzactii/documente deja extrase.
- Insight-uri simple: anomalii, comparativ luna curenta vs medie.

---

# RUN H14 - Bonuri/Detalii tranzactie (line items editabile)

## Scop
Fiecare tranzactie (manuala sau din bon) poate avea "detalii bon" (line items) editabile si vizibile la click.

## Dependente
- H04 (extractii), H05 (tranzactii/conturi) recomandat.

## Scope
- W1: backend/models.py, backend/main.py, backend/sql/transaction_items.sql
- W2: project/economii-tranzactii.html, project/js/economii.js, project/css/economii.css, project/js/i18n.js
- W3: backend/sql/** + QA

## Cerinte
- Tranzactie manuala: user poate adauga/edita linii (produs, cantitate, pret unitar, total).
- Tranzactie din bon: liniile vin din extractia AI, dar sunt editabile in UI.
- Click pe tranzactie -> modal "Detalii bon" cu antet (data, magazin, total) + lista linii.
- Nu stocam JSON brut pentru linii; folosim tabel dedicat.

## TASKS
### [W1 BACKEND]
- T1: Tabel `transaction_items` cu FK la `finance_transactions`:
  - id, transaction_id, name, quantity, unit_price, line_total, currency, created_at, updated_at.
- T2: Endpointuri CRUD linii:
  - `GET /finance/transactions/{id}/items`
  - `POST /finance/transactions/{id}/items`
  - `PATCH /finance/transaction-items/{item_id}`
  - `DELETE /finance/transaction-items/{item_id}`
- T3: Integrare cu confirmare extract:
  - cand user confirma extractul, liniile extrase se salveaza in `transaction_items`.

### [W2 FRONTEND]
- T1: Badge/indicator pe tranzactiile cu linii (ex: "Bon").
- T2: Modal "Detalii bon" cu afisare + editare linii.
- T3: Pentru tranzactii manuale, permite adaugare/edita linii in acelasi modal.
- T4: Salveaza modificarile prin endpointurile dedicate.

### [W3 DB/QA]
- QA: creare/editare/stergere linii, pentru:
  - tranzactie manuala
  - tranzactie din bon (extract confirmat)
- QA: verificare acces pe household + izolare user.

---

# RUN H15 - Import PDF extrase de cont (statement -> tranzactii)

## Scop
Userul poate incarca PDF-uri de extrase bancare, care sunt transformate in tranzactii (venit/cheltuieli).

## Dependente
- H07 (UI import) recomandat; H04 (pipeline AI) recomandat.

## Scope
- W1: backend/main.py, backend/services/document_ai/* (extindere parser), backend/models.py, backend/sql/statement_imports.sql (nou)
- W2: project/economii-import.html, project/js/economii-import.js, project/js/i18n.js
- W3: backend/sql/** + QA

## Cerinte
- Accepta PDF ca sursa noua de import (extrase bancare).
- Mapare tranzactii:
  - directie (income/expense) din semn sau tip tranzactie,
  - data, descriere, suma, valuta, cont (optional).
- Duplicates safe:
  - detectie duplicat pe (data, suma, descriere, cont) cu optiune "skip".
- Review obligatoriu inainte de creare (preview lista + selectii).
- Localizare UI + raport import pe limba userului.

## TASKS
### [W1 BACKEND]
- T1: Endpoint upload PDF statement:
  - `POST /finance/import/statement-pdf`
- T2: Pipeline parse (AI-first, OCR fallback daca PDF e scanat).
- T3: Persistenta importului:
  - tabel `statement_imports` + status + summary,
  - tranzactiile se creeaza doar dupa confirmare user.

### [W2 FRONTEND]
- T1: UI upload PDF statement + preview tranzactii propuse.
- T2: UI confirmare/skip pe randuri inainte de creare.
- T3: Integrare cu filtre/perioada existente (dupa creare).

### [W3 DB/QA]
- QA: import PDF cu:
  - tranzactii corecte (income/expense),
  - detectie duplicate,
  - confirmare partiala.
