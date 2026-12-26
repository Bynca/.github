## Issue

Closes #
<!-- Una riga per issue chiusa: "Closes #12" oppure "Closes Bynca/<repo>#12".
     Solo le parole chiave inglesi (Closes, Fixes, Resolves) chiudono la issue al merge:
     "Chiude #12" non la chiude. Se la PR non chiude nulla: "Collegata a #12". -->

## Cosa cambia

<!-- Due o tre righe: che cosa cambia e perché. I dettagli stanno nel diff. -->

## Criteri di accettazione

<!-- Una riga per ogni AC della issue, nello stesso ordine e con lo stesso numero.
     Prova: il test, il log, la schermata o il comando che lo dimostra.
     Esito: ✅ fatto · ❌ non fatto · ⏸ non provato (e il perché nella sezione sotto). -->

| AC | Prova | Esito |
|---|---|---|
| AC1 | | |
| AC2 | | |

## Non provato o fuori perimetro

<!-- Che cosa resta da fare o da provare e perché: costo, via della persona,
     dati reali non ancora disponibili, dipendenza aperta. Scrivi "Niente" se è tutto provato. -->

## Rischi e come si torna indietro

<!-- Che cosa può andare storto dopo il merge e come si annulla:
     revert del commit, migrazione inversa, tag precedente. -->

## Controlli

- [ ] CI verde
- [ ] La modifica resta nel perimetro della issue
- [ ] `CHANGELOG.md` aggiornato (una riga)
- [ ] Documentazione toccata aggiornata (docs/, README, vademecum)
- [ ] Controlli propri del repository fatti (sono elencati nel suo `CLAUDE.md`)
- [ ] Nessun segreto, token o dato riservato nel codice, nei log o in questa PR

Il merge lo fa una persona, con squash merge.
