# Confronto: servizio pronto (Supabase Europa) vs server proprio

Preparato il 2026-12-16 su approvazione di Gianmarco (proposta A). **Nessun account creato, nessun acquisto, nessuna migrazione.** È un'alternativa a `PROPOSTA-SERVER.md`, non un'aggiunta: sceglie Gianmarco dopo i costi. Prezzi IVA esclusa; cambio indicativo 1 USD ≈ 0,933 € (16/12/2026). Contesto: 2 utenti (segretaria + tecnico), dati clienti/preventivi/fatture.

## Supabase in Europa (regione Francoforte `eu-central-1`)
- **Free 0 €**: 500 MB database, 1 GB file, **nessun backup automatico**, progetto **in pausa dopo ~1 settimana** di inattività. Solo per prototipo con dati finti, non per clienti veri.
- **Pro da 25 USD/mese** (~23,30 €): 8 GB database, 100 GB file, utenti Auth ampiamente sufficienti, **backup giornalieri conservati 7 giorni**, nessuna pausa. Il motivo per pagarlo non è la capacità (sovradimensionata per 2 utenti) ma backup e affidabilità.
- **PITR** (ripristino a un istante preciso): +100 USD/mese — sproporzionato per questa azienda; meglio Pro + export cifrato periodico fuori da Supabase e prova di ripristino.
- **Costo annuo realistico**: 25 USD × 12 ≈ 280 € + dominio `.it` ~12 € = **circa 292 €/anno + IVA**. Avvio: nessuna una tantum di listino (escluso il lavoro di configurazione).
- **GDPR**: scegliere la regione specifica Francoforte (non l'opzione generica «Europe», che può includere Londra/Zurigo). Dati primari e backup restano in regione; esiste DPA con clausole standard, ma il contraente è Supabase Pte. Ltd. (Singapore) e tra i sub-processor c'è AWS/altri fornitori anche USA: regione UE ≠ solo giurisdizione UE. Informativa privacy, registro trattamenti, conservazione e gestione accessi restano all'azienda.
- **Login/ruoli**: Auth pronta; ruoli segretaria/tecnico da modellare con policy (RLS) — la segretaria non deve poter leggere costi/margini nemmeno via API.
- **Manutenzione**: bassa, ~0,5–1 h/mese (accessi, costi, export backup); patching gestito da Supabase.

## Server proprio (tipo Hetzner, datacenter UE)
- La taglia economica CX23 (2 vCPU, 4 GB, 40 GB, **5,99 €/mese**) al 16/12/2026 risulta **non disponibile** sul listino ufficiale. Ordinabile la CPX22: **16,99 €/mese** (Helsinki) o **19,99 €/mese** (Norimberga), 2 vCPU/4 GB/80 GB.
- Backup automatici: **+20%** del prezzo server; serve comunque una copia cifrata fuori dal provider. Dominio `.it` ~9–12 €/anno.
- **Totale annuo**: CX23 se torna disponibile ≈ **98 €/anno**; CPX22 ≈ **257–300 €/anno** (+IVA). Avvio: nessun setup di listino, esclusi installazione/hardening.
- **GDPR**: datacenter Germania/Finlandia + DPA Hetzner, meno trasferimenti extra-UE; ma sicurezza e configurazione ricadono sull'azienda.
- **Login/ruoli**: da implementare e mantenere (password, reset, eventuale MFA).
- **Manutenzione**: **2–4 h/mese** + incidenti (aggiornamenti SO/database/app, HTTPS, firewall, backup, monitoraggio). Se pagata a un esterno, il risparmio sparisce.

## Tabella
| Criterio | Supabase Pro Francoforte | Hetzner CX23 (se disponibile) | Hetzner CPX22 |
|---|---|---|---|
| Primo anno / mantenimento | ≈292 €/anno | ≈98 €/anno | 257–300 €/anno |
| Backup | giornaliero, 7 giorni | +20%, copia esterna da fare | +20%, copia esterna da fare |
| GDPR | dati a Francoforte, DPA+SCC, contraente Singapore | UE, DPA, più responsabilità propria | come CX23 |
| Login/ruoli | Auth pronta, RLS da impostare | tutto da fare/mantenere | tutto da fare/mantenere |
| Manutenzione | 0,5–1 h/mese | 2–4 h/mese + incidenti | 2–4 h/mese + incidenti |
| Rischio | dipendenza fornitore extra-UE, add-on | disponibilità + fai-da-te | costo simile a Supabase, più lavoro |

## Raccomandazione (decide Gianmarco)
Prototipo: Free con dati finti. Produzione senza sistemista: **Supabase Pro Francoforte ~292 €/anno**, export esterno periodico, niente PITR. Server proprio conveniente solo se CX23 torna ordinabile **e** qualcuno segue davvero patch/backup/sicurezza. La vecchia stima 80–100 €/anno di `PROPOSTA-SERVER.md` vale solo nello scenario CX23: a dicembre 2026 non è un costo garantito.

## Fonti (verifica 16/12/2026)
- Supabase piani/prezzi: https://supabase.com/llms-full.txt
- Hetzner CX23 non disponibile: https://www.hetzner.com/cloud/cost-optimized/
- Prezzi Hetzner/backup +20%: https://vpshostingradar.com/posts/hetzner-pricing/
- Dominio .it: https://uptimemag.com/en/comparisons/domain-renewal-2026-it-com-eu-pricing-compared
