# Ritorno

Web app per ristoranti che raccoglie i dati dei clienti al tavolo (QR), li profila e li fa tornare con email automatiche e una tessera fedeltà a timbri. "Ritorno" è un nome provvisorio.

## Stato

- `demo/index.html`: demo cliccabile per Moov, con clienti e numeri inventati. È un file unico: si apre direttamente nel browser, senza installare nulla. Serve a capire il funzionamento prima di costruire l'MVP.
- MVP vero (Next.js + Supabase in UE + Vercel, email con Brevo): da costruire dopo la demo, con Moov come primo ristorante pilota.

## Cosa fa la demo

- **Vista cliente**: dal QR il gatto oracolo chiede nome e data di nascita e dà un buon auspicio; poi offre un dono (premio sicuro, la sorte sceglie solo quale) che si riscuote lasciando email o cellulare, con consensi separati e facoltativi; tessera a 10 timbri.
- **Pannello ristoratore**: tasso di ritorno a 60 giorni, lista clienti e scheda cliente (visite, spesa, consensi, cancellazione dati), segmenti automatici, email automatiche simulate, fedeltà, impostazioni del gatto oracolo (premi e probabilità) e premi da riscattare.

Le modifiche fatte nella demo restano solo nel browser (localStorage). Nessun messaggio viene inviato.
