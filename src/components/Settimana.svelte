<script lang="ts">
  /* Vista Settimana (B4, B7, B8, C1): «Proponi settimana», carte proposte (tratteggiate) e bloccate (🔒), «Da pianificare».
     Tocca una carta per sceglierla, poi un comando o una fascia dove spostarla, anche in un'altra settimana.
     Fase 7: frecce e calendario per qualsiasi settimana; le passate sono solo da guardare. */
  import { untrack } from "svelte";
  import { BATTERIE, AREE } from "../lib/energia";
  import {
    aggiungiFesta, archivio, bloccaTutte, cambiaBlocco, eliminaFesta, generaOccorrenze, minutiDi, proponiSettimana,
    ritmoDellaSettimana, scegliRitmo, segnaFatta, sposta, togliDallaSettimana, serieDi, saltaOccorrenza, type Attivita,
    type PostoNuovo,
  } from "../lib/dati.svelte";
  import { nelPool } from "../lib/pianificatore";
  import { formatoDurata, passaFiltro, vista } from "../lib/vista.svelte";
  import {
    chiaveData, daChiave, etichetta, fasceDelGiorno, festaDelGiorno, festivo, giorniDellaSettimana, indiceSettimana, lunedi, ora,
    type Fascia,
  } from "../lib/fasce";
  import Icona from "./Icona.svelte";
  import CampoData from "./CampoData.svelte";

  let { onApri, onNuovaQui }: { onApri: (a: Attivita) => void; onNuovaQui: (posto: PostoNuovo) => void } = $props();

  const oggi = new Date();
  const chiaveOggi = chiaveData(oggi);
  const lunediOggi = chiaveData(lunedi(oggi));

  let inizio = $state(lunedi(oggi));
  const chiaveSettimana = $derived(chiaveData(inizio));
  const giorni = $derived(giorniDellaSettimana(inizio));
  const chiavi = $derived(giorni.map(chiaveData));
  const corrente = $derived(chiaveSettimana === lunediOggi);
  /** Settimana passata: solo da guardare. */
  const passata = $derived(chiaveSettimana < lunediOggi);
  const daGiorno = $derived(corrente ? indiceSettimana(oggi) : 0);

  const nomeGiorno = new Intl.DateTimeFormat("it-IT", { weekday: "short" });
  const nomeMese = new Intl.DateTimeFormat("it-IT", { month: "long" });
  const titolo = $derived.by(() => {
    const fine = giorni[6];
    const anno = inizio.getFullYear() !== oggi.getFullYear() || fine.getFullYear() !== oggi.getFullYear() ? ` ${fine.getFullYear()}` : "";
    return inizio.getMonth() === fine.getMonth()
      ? `${inizio.getDate()}–${fine.getDate()} ${nomeMese.format(fine)}${anno}`
      : `${inizio.getDate()} ${nomeMese.format(inizio)} – ${fine.getDate()} ${nomeMese.format(fine)}${anno}`;
  });
  const areaDi = (id: string) => AREE.find((a) => a.id === id)!;
  const orario = (a: Attivita) => (a.posto ? `${ora(a.posto.inizio)}–${ora(a.posto.fine)}` : "");

  const ritmo = $derived(ritmoDellaSettimana(chiaveSettimana));
  const inSettimana = $derived(archivio.dati.attivita.filter((a) => a.posto && chiavi.includes(a.posto.data)));
  const daPianificare = $derived(
    archivio.dati.attivita.filter((a) => a.stato === "da-pianificare" && nelPool(a, chiavi, lunediOggi) && passaFiltro(a, vista.filtro)),
  );
  const proposte = $derived(inSettimana.filter((a) => !a.posto!.bloccato && a.stato !== "fatta").length);

  let scelta = $state<string | null>(null);
  let esito = $state("");
  const attivitaScelta = $derived(archivio.dati.attivita.find((a) => a.id === scelta) ?? null);

  /* Le volte delle serie nascono quando apri una settimana (anche futura), mai in una passata. Idempotente. */
  $effect(() => {
    const lun = inizio;
    $state.snapshot(archivio.dati.serie);
    if (archivio.fase !== "pronto" || chiaveData(lun) < lunediOggi) return;
    untrack(() => generaOccorrenze(lun, chiaveData(lun) === lunediOggi ? indiceSettimana(oggi) : 0));
  });

  /* La carta scelta resta scelta cambiando settimana: si può spostare in un'altra. Non in una passata. */
  function vaiA(g: Date): void {
    inizio = lunedi(g);
    esito = "";
    if (chiaveData(inizio) < lunediOggi) scelta = null;
  }
  const cambiaSettimana = (n: number) => vaiA(new Date(inizio.getFullYear(), inizio.getMonth(), inizio.getDate() + 7 * n));

  /* Carte che cominciano in una fascia, e attività lunghe che la attraversano («↳»). */
  function nellaFascia(chiave: string, f: Fascia) {
    const qui = inSettimana.filter((a) => a.posto!.data === chiave && a.posto!.inizio < f.fine && a.posto!.fine > f.inizio);
    return qui
      .map((a) => ({ a, inizia: a.posto!.inizio >= f.inizio, nascosta: !passaFiltro(a, vista.filtro) }))
      .sort((x, y) => x.a.posto!.inizio - y.a.posto!.inizio);
  }

  /* E1: fasce contigue coperte per intero dalla stessa attività visibile diventano un solo blocco. */
  function blocchiDelGiorno(chiave: string, fasce: readonly Fascia[]) {
    const blocchi: {
      fascia: Fascia; fine: number; voci: ReturnType<typeof nellaFascia>; unito: boolean; pausa: { da: number; a: number } | null;
    }[] = [];
    let i = 0;
    while (i < fasce.length) {
      const fascia = fasce[i];
      const voci = nellaFascia(chiave, fascia);
      const pausa = i > 0 && fascia.inizio !== fasce[i - 1].fine ? { da: fasce[i - 1].fine, a: fascia.inizio } : null;
      let j = i;
      if (voci.length === 1 && !voci[0].nascosta && voci[0].inizia) {
        const id = voci[0].a.id;
        while (j + 1 < fasce.length && fasce[j + 1].inizio === fasce[j].fine) {
          const v = nellaFascia(chiave, fasce[j + 1]);
          if (v.length === 1 && !v[0].nascosta && v[0].a.id === id) j++;
          else break;
        }
      }
      blocchi.push({ fascia, fine: fasce[j].fine, voci, unito: j > i, pausa });
      i = j + 1;
    }
    return blocchi;
  }

  function proponi(): void {
    const fuori = proponiSettimana(giorni, daGiorno, ritmo, corrente ? minutiDi(new Date()) : 0);
    scelta = null;
    esito = fuori ? `${fuori} ${fuori === 1 ? "resta" : "restano"} da pianificare.` : "Tutto pianificato.";
  }

  function scegli(id: string): void {
    scelta = scelta === id ? null : id;
  }

  function mettiQui(chiave: string, f: Fascia): void {
    if (!scelta) return;
    sposta(scelta, chiave, f.inizio);
    scelta = null;
  }

  function cambiaFesta(giorno: Date): void {
    const k = chiaveData(giorno);
    const festa = festaDelGiorno(giorno, archivio.dati);
    if (!festa) aggiungiFesta(k, k, "");
    else if (festa.dal === festa.al) eliminaFesta(festa.id);
  }

  /* Fase 8: tieni premuto (500 ms) o clic destro sulla zona vuota di uno slot = «Nuova attività» già messa lì.
     Non nelle settimane passate, non con una carta scelta (vale il tocco), non sulle carte.
     Se il dito si sposta più di 10 px è uno scorrimento. */
  const PRESSIONE_MS = 500;
  const TOLLERANZA_PX = 10;
  let premuto = $state<string | null>(null);
  let pressione: { timer: ReturnType<typeof setTimeout>; x: number; y: number } | null = null;
  let ultimaApertura = 0;
  const puoCreare = $derived(!passata && !scelta && archivio.fase === "pronto");
  const suCarta = (e: Event): boolean => !!(e.target as Element).closest(".card, .card-cont, .hidden-mark");

  function apriQui(chiave: string, f: Fascia): void {
    annullaPressione();
    ultimaApertura = Date.now();
    onNuovaQui({ data: chiave, inizio: f.inizio, fine: f.fine });
  }
  function iniziaPressione(e: PointerEvent, chiave: string, f: Fascia): void {
    if (!puoCreare || !e.isPrimary || e.button !== 0 || suCarta(e)) return;
    annullaPressione();
    premuto = `${chiave}|${f.inizio}`;
    pressione = { x: e.clientX, y: e.clientY, timer: setTimeout(() => apriQui(chiave, f), PRESSIONE_MS) };
  }
  function muoviPressione(e: PointerEvent): void {
    if (pressione && Math.hypot(e.clientX - pressione.x, e.clientY - pressione.y) > TOLLERANZA_PX) annullaPressione();
  }
  function annullaPressione(): void {
    if (pressione) clearTimeout(pressione.timer);
    pressione = null;
    premuto = null;
  }
  /* Clic destro (mouse). Su Android anche il tieni premuto manda «contextmenu»: una sola apertura per pressione. */
  function menuContestuale(e: MouseEvent, chiave: string, f: Fascia): void {
    if (!puoCreare || suCarta(e)) return;
    e.preventDefault();
    if (Date.now() - ultimaApertura > 1000) apriQui(chiave, f);
  }
  $effect(() => () => annullaPressione());
</script>

<section class="week" aria-labelledby="week-title">
  <header class="pane-head">
    <div class="week-nav">
      <h1 id="week-title">Settimana {titolo}</h1>
      <span class="week-arrows">
        <button type="button" class="icon-button" onclick={() => cambiaSettimana(-1)} aria-label="Settimana prima"><Icona nome="prima" /></button>
        <button type="button" class="icon-button" onclick={() => cambiaSettimana(1)} aria-label="Settimana dopo"><Icona nome="dopo" /></button>
        <CampoData valore={chiaveSettimana} settimana icona etichetta="Vai a un giorno" onScegli={(k) => vaiA(daChiave(k))} />
        {#if !corrente}<button type="button" class="text-button" onclick={() => vaiA(oggi)}>Torna a oggi</button>{/if}
      </span>
    </div>
    <div class="head-tools">
      <label class="field-inline">
        <span class="muted">Ritmo</span>
        <select class="input" value={ritmo.id} disabled={passata} onchange={(e) => scegliRitmo(chiaveSettimana, e.currentTarget.value)}>
          {#each archivio.dati.ritmi as r (r.id)}<option value={r.id}>{r.nome}</option>{/each}
        </select>
      </label>
      {#if passata}
        <span class="muted">Settimana passata: solo da guardare.</span>
      {:else}
        {#if proposte}
          <button type="button" class="text-button" onclick={() => bloccaTutte(chiavi)}>Accetta tutte ({proposte})</button>
        {/if}
        <button type="button" class="ink-button" onclick={proponi} disabled={archivio.fase !== "pronto"}>Proponi settimana</button>
      {/if}
    </div>
  </header>

  {#if attivitaScelta}
    <div class="pick-bar" role="toolbar" aria-label="Attività scelta">
      <span class="pick-title">{areaDi(attivitaScelta.area).icona} {attivitaScelta.titolo}</span>
      <span class="muted">Tocca una fascia per metterla lì.</span>
      {#if attivitaScelta.posto}
        <button type="button" class="text-button" onclick={() => cambiaBlocco(attivitaScelta.id)}>{attivitaScelta.posto.bloccato ? "🔓 Sblocca" : "🔒 Blocca"}</button>
        {#if !serieDi(attivitaScelta)}
          <button type="button" class="text-button" onclick={() => { togliDallaSettimana(attivitaScelta.id); scelta = null; }}>Togli</button>
        {/if}
        <button type="button" class="text-button" onclick={() => segnaFatta(attivitaScelta.id, attivitaScelta.stato !== "fatta")}>{attivitaScelta.stato === "fatta" ? "Da fare" : "Fatta"}</button>
      {/if}
      {#if serieDi(attivitaScelta)}
        <button type="button" class="text-button" onclick={() => { saltaOccorrenza(attivitaScelta.id); scelta = null; }}>Salta</button>
      {/if}
      <button type="button" class="text-button" onclick={() => onApri(attivitaScelta)}>Modifica</button>
      <button type="button" class="text-button" onclick={() => (scelta = null)}>Chiudi</button>
    </div>
  {:else if esito || vista.tornate}
    <p class="week-note" role="status">
      {#if vista.tornate}{vista.tornate} {vista.tornate === 1 ? "attività è tornata" : "attività sono tornate"} dalla settimana scorsa. {/if}{esito}
    </p>
  {/if}

  <div class="week-body">
    <aside class="tray" aria-label="Attività fuori dalla settimana">
      <h2>Da pianificare <span class="muted">{daPianificare.length}</span></h2>
      <ul>
        {#each daPianificare as a (a.id)}
          <li>
            <button type="button" class="tray-card" class:picked={scelta === a.id} onclick={() => scegli(a.id)} disabled={passata} style:--tone={areaDi(a.area).colore}>
              <span aria-hidden="true">{areaDi(a.area).icona}</span>
              <span class="grow">{a.titolo}{#if serieDi(a)} <span aria-hidden="true">↻</span>{/if}</span>
              <span class="muted">{formatoDurata(a.durata)}</span>
            </button>
          </li>
        {:else}
          <li class="muted tray-empty">Niente da pianificare.</li>
        {/each}
      </ul>
    </aside>

    <div class="week-grid" class:placing={!!scelta}>
      {#each giorni as giorno, gi (chiavi[gi])}
        {@const fasce = fasceDelGiorno(giorno, archivio.dati)}
        {@const festa = festaDelGiorno(giorno, archivio.dati)}
        <div class="day" class:today={chiavi[gi] === chiaveOggi} class:past={chiavi[gi] < chiaveOggi} class:holiday={festivo(giorno, archivio.dati)}>
          <h2 class="day-head">
            <span class="day-name">{nomeGiorno.format(giorno)}</span>
            <span class="day-date">{giorno.getDate()}</span>
            {#if chiavi[gi] === chiaveOggi}<span class="today-chip">oggi</span>{/if}
            {#if indiceSettimana(giorno) < 5}
              <button
                type="button"
                class="party"
                class:on={!!festa}
                onclick={() => cambiaFesta(giorno)}
                disabled={passata || (!!festa && festa.dal !== festa.al)}
                aria-pressed={!!festa}
                title={festa ? (festa.dal !== festa.al ? `Fa parte di «${festa.nome || "Ferie"}»: cambiala in Il mio ritmo › Feste e ferie` : "Torna giorno feriale") : "Segna come festivo"}
              >🎉</button>
            {/if}
          </h2>
          {#if festa?.nome}<p class="day-note">{festa.nome}</p>{/if}
          <ol class="slots">
            {#each blocchiDelGiorno(chiavi[gi], fasce) as blocco (blocco.fascia.inizio)}
              {@const fascia = blocco.fascia}
              {@const intervallo = blocco.unito ? { ...fascia, fine: blocco.fine } : fascia}
              {#if blocco.pausa}
                <li class="pause" aria-label="Pausa">pausa {ora(blocco.pausa.da)}–{ora(blocco.pausa.a)}</li>
              {/if}
              <li
                class="slot"
                class:has-cards={blocco.voci.length > 0}
                class:pressing={premuto === `${chiavi[gi]}|${fascia.inizio}`}
                style:--span={Math.max(1, (fascia.fine - fascia.inizio) / 60)}
                onpointerdown={(e) => iniziaPressione(e, chiavi[gi], intervallo)}
                onpointermove={muoviPressione}
                onpointerup={annullaPressione}
                onpointercancel={annullaPressione}
                onpointerleave={annullaPressione}
                oncontextmenu={(e) => menuContestuale(e, chiavi[gi], intervallo)}
              >
                {#if scelta}
                  <button type="button" class="slot-drop" onclick={() => mettiQui(chiavi[gi], fascia)} aria-label="Metti {attivitaScelta?.titolo} {nomeGiorno.format(giorno)} {etichetta(intervallo)}"></button>
                {/if}
                <span class="slot-time">{etichetta(intervallo)}</span>
                {#each blocco.voci as { a, inizia, nascosta } (a.id)}
                  {#if nascosta}
                    <span class="hidden-mark" title="Occupata da un'attività nascosta dal filtro"></span>
                  {:else if inizia}
                    <button
                      type="button"
                      class="card"
                      class:proposed={!a.posto!.bloccato}
                      class:done={a.stato === "fatta"}
                      class:picked={scelta === a.id}
                      style:--tone={areaDi(a.area).colore}
                      onclick={() => scegli(a.id)}
                      disabled={passata}
                      aria-label="{a.titolo}{serieDi(a) ? ', si ripete' : ''}, {orario(a)}, {a.posto!.bloccato ? 'bloccata' : 'proposta'}{a.stato === 'fatta' ? ', fatta' : ''}"
                    >
                      <span class="card-top">
                        <span class="card-area" aria-hidden="true">{areaDi(a.area).icona}</span>
                        {#if serieDi(a)}<span class="card-lock" aria-hidden="true">↻</span>{/if}
                        <span class="card-title">{a.titolo}</span>
                        {#if a.posto!.bloccato}<span class="card-lock" aria-hidden="true">🔒</span>{/if}
                      </span>
                      <span class="card-why">{orario(a)} · {a.posto!.perche}</span>
                    </button>
                  {:else}
                    <span class="card-cont">↳ {a.titolo}</span>
                  {/if}
                {/each}
              </li>
            {/each}
          </ol>
        </div>
      {/each}
    </div>
  </div>

  <footer class="legend" aria-label="Legenda">
    {#each BATTERIE as b (b.id)}<span><span class="legend-icon" style:--tone={b.colore}>{b.icona}</span>{b.nome}</span>{/each}
    <span class="legend-sep" aria-hidden="true"></span>
    {#each AREE as a (a.id)}<span><span class="legend-icon" style:--tone={a.colore}>{a.icona}</span>{a.nome}</span>{/each}
  </footer>
</section>
