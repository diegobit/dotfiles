# T3 Code su macOS

La patch per T3 Code (Beta) parte da v0.1.18
(`54edf6af83e72fefa86c2977afdd762b9075101c`). Il tema è un backup separato.
Le build e i sorgenti locali vivono in `~/Library/Application Support/t3-custom`.

## Installazione e aggiornamento

Con Git, Node, pnpm e Python 3 disponibili, salva le bozze ed esegui
`t3-update-frontend` oppure `~/dotfiles/bin/t3-update-frontend`.
Il comando recupera il tag della versione installata, applica la patch a una
copia temporanea, installa le dipendenze dal lockfile e verifica tipi, stile e
test in Chromium. Compila solo il frontend. Non avvia server.

Alla prima attivazione scegli **View → Use Custom Frontend…**, incolla il
percorso assoluto stampato alla fine e scegli **Trust and Use**.
Il frontend ha i permessi dell'app. Usa solo codice che hai verificato.

Gli aggiornamenti successivi sostituiscono la cartella `current` in un'unica
operazione. T3 Code può ricaricare la finestra automaticamente. La build
precedente resta in `builds/previous-*`. Se manca il tag, la patch è
incompatibile o i test falliscono, la build attiva resta intatta. Per tornare
all'interfaccia inclusa usa **View → Restore Bundled Frontend**.

## Manutenzione

Il comando usa i tag di `upstream` senza cambiare il checkout di lavoro.
Dopo aver adattato i sorgenti al tag desiderato, rigenera la patch dalla
radice dei dotfiles, sostituendo il tag e includendo anche eventuali nuovi
file con `git add` nel checkout dei sorgenti.

```bash
git -C "$HOME/Library/Application Support/t3-custom/upstream" diff v0.1.18 -- apps/web > utils/t3code/sidebar.patch
```

Per ripristinare il tema, chiedi all'agente di applicare `theme.json` tramite
`t3_theme_set` con ID `sidebar-divider`. Il comando di build lascia invariato il tema.

## Inbox

I gruppi seguono la posizione della chat attiva più recente. I gruppi fissati restano in alto.

## Scorciatoie Mac

⌘⇧U apre gli environment, ⌘⇧I i progetti e ⌘⇧Y azzera entrambi i filtri.
La ricerca rimane invariata. Add project resta disponibile nel menu Progetti.
Le scorciatoie sono locali al frontend e non compaiono nelle impostazioni.

Quando tutte le macchine sono selezionate, un clic su una macchina seleziona solo quella. Con una selezione parziale ogni clic aggiunge o rimuove la singola macchina.

I tag sotto la ricerca permettono di rimuovere separatamente il filtro environment e quello dei progetti.

## Usage limits (extended)

Nel menu contestuale di Thread details la voce Usage limits (extended) è attiva per
impostazione predefinita. Condivide la posizione di Usage limits e si può
nascondere indipendentemente. Il pulsante con i cursori apre la selezione
degli account. Visibilità e selezione restano memorizzate su questo dispositivo.

Il riepilogo usa gli ultimi limiti disponibili da tutti gli environment, come
Usage → Limits. Mostra le finestre comunicate dai provider e le quote HTTP.
Passa il mouse sulle percentuali per leggere il tempo al rinnovo, se disponibile.

Il pulsante dei cursori accanto al primo account permette di scegliere anche
le singole quote. Per Antigravity sono preselezionate Session e Weekly.
La sezione mostra due colonne di account senza scorrimento interno. Le barre da 3 px usano la palette scelta per Codex AIT, Codex Shared, Codex DG, Claude e Antigravity e i colori di Usage per gli altri account.

Usa le frecce ↑ e ↓ nella selezione degli account per riordinarli. L’ordine viene salvato automaticamente su questo dispositivo e si legge da sinistra a destra, riga per riga.
