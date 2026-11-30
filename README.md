# mt5-bridge

Esegue su un conto CFD MetaTrader 5 (prop tipo FTMO) le strategie che girano in MultiCharts su NQ e GC,
senza riscriverle: il segnale resta quello del futures, MT5 fa solo da esecutore.

**Stato:** fermo. Dal 28/11/2026 si lavora su un solo conto prop (LucidFlex, futures), niente FTMO per ora.
Provato su una challenge FTMO free dal 05/11 all'11/11/2026, i trade sono in `test/`.

Il progetto completo, con perché, formato dei file, installazione e soglie del test, è in [`SPEC.md`](SPEC.md).

## Come funziona (v2, bridge a stato)

```text
strategia sul grafico MC → Mario_BridgeStato (indicatore, ogni tick) → mario_stato_<STRAT>.csv
                         → MarioBridgeStato.mq5 (ogni secondo) → conto CFD
```

L'indicatore scrive la **posizione** della strategia, non gli eventi: una riga per strategia, per esempio
`DPB;NQ;-1;120.00;FINE` (DPB short 1 micro, stop d'emergenza a 120 punti). L'EA allinea MT5 solo quando
la posizione cambia, con uno stop d'emergenza sul server del broker. I segnali MultiCharts non si toccano.

## File

| File | Dove va | Cosa fa |
|---|---|---|
| `MarioBridgeStato.mq5` | MT5, `MQL5/Experts` | EA v2: legge i file di stato e allinea il conto |
| `Mario_BridgeStato.txt` | MultiCharts, Indicator | v2: scrive la posizione della strategia a ogni tick |
| `Mario_PosTest.txt` | MultiCharts, Indicator | test del 09/11: l'indicatore vede il fill a metà barra? (sì) |
| `MarioBridge.mq5`, `Mario_Bridge.txt` | — | v1, bridge a eventi: solo storia, sostituito dalla v2 |
| `test/ftmo_free_*.csv` | — | trade del test su FTMO free, v1 e v2, uno per riga |

## Strategie collegate

Input dell'indicatore `Mario_BridgeStato` su ogni grafico:

| Grafico MC | `Strat` | `Strum` | `StopEmergenzaPts` | Simbolo MT5 |
|---|---|---|---|---|
| `Drift_LIVE` | DPB | NQ | 120 | US100.cash |
| `Mario_OvernightBiasORB` | OBO | NQ | 300 | US100.cash |
| `MarioGoldAsianRange` | GAR | GC | 60 | XAUUSD |

`MicroPerContratto` resta 1 se il grafico è MNQ/MGC.

## Installazione in breve

1. `MarioBridgeStato.mq5` in `MQL5/Experts`, compila (F7), mettilo su un grafico qualsiasi con *Algo Trading* acceso.
   Il log d'avvio deve dire `margine: hedging`.
2. PowerLanguage Editor: **New → Indicator** `Mario_BridgeStato`, incolla `Mario_BridgeStato.txt`, compila.
3. Sui tre grafici aggiungi l'indicatore accanto alla strategia, con gli input della tabella sopra e
   **Update on every tick** acceso.
4. Automazione MultiCharts accesa su tutti e tre i grafici (senza conto futures: broker Paper Trader).

Conto in USD e in modalità hedging: i dettagli e le cose da controllare sul conto sono in `SPEC.md`.
