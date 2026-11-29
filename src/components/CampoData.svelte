<script lang="ts">
  /* Campo data dell'app, al posto di <input type="date">: un bottone che mostra il giorno («sab 6 dic 2026») e apre
     Calendario.svelte in un popover nel top layer, sopra le finestre <dialog> e fuori dagli scroll.
     Esc, un tocco fuori o la scelta lo chiudono; il fuoco torna al campo. Guida: docs/sviluppo.md › Calendario. */
  import { onDestroy, tick } from "svelte";
  import { daChiave } from "../lib/fasce";
  import Calendario from "./Calendario.svelte";
  import Icona from "./Icona.svelte";

  let {
    valore = $bindable(""), min, richiesto = false, vuoto = "Nessuna", settimana = false, icona = false, etichetta, onScegli,
  }: {
    /** AAAA-MM-GG, "" = vuoto. */
    valore?: string;
    min?: string;
    /** Obbligatorio nel form (blocca l'invio se vuoto); senza, il calendario offre «Togli». */
    richiesto?: boolean;
    /** Testo del campo vuoto. */
    vuoto?: string;
    /** Evidenzia la settimana del giorno, non il giorno (Settimana › 📅). */
    settimana?: boolean;
    /** Solo il bottone 📅, senza il testo della data; serve `etichetta`. */
    icona?: boolean;
    /** Nome accessibile del bottone e del calendario. */
    etichetta?: string;
    onScegli?: (chiave: string) => void;
  } = $props();

  const formato = new Intl.DateTimeFormat("it-IT", { weekday: "short", day: "numeric", month: "short", year: "numeric" });
  let aperto = $state(false);
  let bottone = $state<HTMLButtonElement>()!;
  let pop: HTMLDivElement;

  /* Sotto il campo; sopra se sotto non c'è spazio; sempre dentro lo schermo. */
  function posiziona(): void {
    const r = bottone.getBoundingClientRect();
    const m = 8;
    const w = pop.offsetWidth;
    const h = pop.offsetHeight;
    const sotto = r.bottom + 6;
    const sopra = r.top - 6 - h;
    const top = sotto + h <= innerHeight - m || sopra < m ? Math.min(sotto, innerHeight - h - m) : sopra;
    pop.style.left = `${Math.max(m, Math.min(r.left, innerWidth - w - m))}px`;
    pop.style.top = `${Math.max(m, top)}px`;
  }

  /* Il bottone e la sua etichetta aprono e chiudono da soli: non contano come «fuori». */
  const fuori = (e: PointerEvent): void => {
    const t = e.target as Node;
    if (!pop.contains(t) && !bottone.contains(t) && !bottone.closest("label")?.contains(t)) chiudi(false);
  };
  function ascolta(attivo: boolean): void {
    if (attivo) {
      document.addEventListener("pointerdown", fuori, true);
      window.addEventListener("resize", posiziona);
      window.addEventListener("scroll", posiziona, true);
    } else {
      document.removeEventListener("pointerdown", fuori, true);
      window.removeEventListener("resize", posiziona);
      window.removeEventListener("scroll", posiziona, true);
    }
  }

  async function apri(): Promise<void> {
    if (aperto) return chiudi(true);
    aperto = true;
    await tick();
    pop.showPopover();
    posiziona();
    (pop.querySelector<HTMLButtonElement>(".sel, .open .month-day, .now") ?? pop.querySelector<HTMLButtonElement>(".month-day:not(:disabled)"))?.focus();
    ascolta(true);
  }

  function chiudi(rifocus: boolean): void {
    if (!aperto) return;
    ascolta(false);
    if (pop.matches(":popover-open")) pop.hidePopover();
    aperto = false;
    if (rifocus) bottone.focus();
  }

  function scegli(k: string): void {
    valore = k;
    onScegli?.(k);
    chiudi(true);
  }

  onDestroy(() => {
    if (aperto) ascolta(false);
  });
</script>

<span class="date-wrap" class:only-icon={icona}>
  {#if icona}
    <button bind:this={bottone} type="button" class="icon-button" aria-label={etichetta} aria-haspopup="dialog" aria-expanded={aperto} onclick={apri}>
      <Icona nome="calendario" />
    </button>
  {:else}
    <button bind:this={bottone} type="button" class="input date-field" class:date-empty={!valore} aria-haspopup="dialog" aria-expanded={aperto} onclick={apri}>
      <span class="date-text">{valore ? formato.format(daChiave(valore)) : vuoto}</span>
      <Icona nome="calendario" />
    </button>
    <!-- Solo per la validazione del form: «richiesto» blocca l'invio come un input normale; se manca la data apre il calendario
         (uno solo, se mancano più date). -->
    <input
      class="visually-hidden"
      tabindex="-1"
      aria-hidden="true"
      required={richiesto}
      value={valore}
      oninvalid={() => {
        if (!document.querySelector(".month-pop:popover-open")) apri();
      }}
    />
  {/if}
  <div
    bind:this={pop}
    class="month-pop"
    popover="manual"
    role="dialog"
    tabindex="-1"
    aria-label={etichetta ?? "Scegli un giorno"}
    onkeydown={(e) => {
      if (e.key !== "Escape") return;
      e.preventDefault();
      e.stopPropagation();
      chiudi(true);
    }}
  >
    {#if aperto}
      <Calendario scelto={valore} {settimana} {min} onScegli={scegli} onTogli={!richiesto && !settimana && valore ? () => scegli("") : undefined} />
    {/if}
  </div>
</span>
