<script lang="ts">
  /* Calendario di un mese: griglia lun–dom sempre di 6 righe, frecce per il mese, «Oggi» e «Togli» in fondo.
     Componente puro: non sa dove sta e non si apre da solo; lo usa CampoData.svelte. Guida: docs/sviluppo.md › Calendario. */
  import { untrack } from "svelte";
  import { chiaveData, daChiave, giorniDellaSettimana, lunedi } from "../lib/fasce";
  import Icona from "./Icona.svelte";

  let { scelto, settimana = false, min, onScegli, onTogli }: {
    /** Giorno scelto (AAAA-MM-GG), "" = nessuno. */
    scelto: string;
    /** true = evidenzia la settimana del giorno scelto (riga intera) invece del giorno. */
    settimana?: boolean;
    /** Primo giorno sceglibile (AAAA-MM-GG); i precedenti sono spenti. */
    min?: string;
    onScegli: (chiave: string) => void;
    /** Se c'è, in fondo compare «Togli» (campo facoltativo). */
    onTogli?: () => void;
  } = $props();

  const INTESTAZIONE = ["lu", "ma", "me", "gi", "ve", "sa", "do"];
  const NOMI = ["lunedì", "martedì", "mercoledì", "giovedì", "venerdì", "sabato", "domenica"];
  const nomeMese = new Intl.DateTimeFormat("it-IT", { month: "long", year: "numeric" });
  const nomeLungo = new Intl.DateTimeFormat("it-IT", { weekday: "long", day: "numeric", month: "long", year: "numeric" });
  const chiaveOggi = chiaveData(new Date());

  /* Si apre sul mese del giorno scelto, altrimenti su quello di oggi. */
  let mese = $state(untrack(() => {
    const d = daChiave(scelto || chiaveOggi);
    return new Date(d.getFullYear(), d.getMonth(), 1);
  }));
  const lunediScelto = $derived(scelto ? chiaveData(lunedi(daChiave(scelto))) : "");
  const righe = $derived.by(() => {
    const lun = lunedi(mese);
    return Array.from({ length: 6 }, (_, i) => giorniDellaSettimana(new Date(lun.getFullYear(), lun.getMonth(), lun.getDate() + 7 * i)));
  });
  const cambiaMese = (n: number) => (mese = new Date(mese.getFullYear(), mese.getMonth() + n, 1));
</script>

<div class="month-head">
  <span class="month-title" aria-live="polite">{nomeMese.format(mese)}</span>
  <button type="button" class="icon-button month-step" onclick={() => cambiaMese(-1)} aria-label="Mese prima"><Icona nome="prima" /></button>
  <button type="button" class="icon-button month-step" onclick={() => cambiaMese(1)} aria-label="Mese dopo"><Icona nome="dopo" /></button>
</div>
<table class="month-grid">
  <thead>
    <tr>{#each INTESTAZIONE as g, i (i)}<th scope="col" abbr={NOMI[i]}>{g}</th>{/each}</tr>
  </thead>
  <tbody>
    {#each righe as riga (chiaveData(riga[0]))}
      <tr class:open={settimana && chiaveData(riga[0]) === lunediScelto}>
        {#each riga as g (chiaveData(g))}
          {@const k = chiaveData(g)}
          <td>
            <button
              type="button"
              class="month-day"
              class:other={g.getMonth() !== mese.getMonth()}
              class:now={k === chiaveOggi}
              class:sel={!settimana && k === scelto}
              disabled={!!min && k < min}
              aria-current={k === chiaveOggi ? "date" : undefined}
              aria-pressed={!settimana ? k === scelto : undefined}
              aria-label={nomeLungo.format(g)}
              onclick={() => onScegli(k)}
            >{g.getDate()}</button>
          </td>
        {/each}
      </tr>
    {/each}
  </tbody>
</table>
<div class="month-foot">
  {#if onTogli}<button type="button" class="text-button" onclick={onTogli}>Togli</button>{/if}
  <button type="button" class="text-button" disabled={!!min && chiaveOggi < min} onclick={() => onScegli(chiaveOggi)}>Oggi</button>
</div>
