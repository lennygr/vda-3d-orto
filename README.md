# vda-3d-orto

Foto aeree per il visualizzatore [vda-3d](https://github.com/lennygr/vda-3d) (https://lennygr.github.io/vda-3d/), servite da GitHub Pages: https://lennygr.github.io/vda-3d-orto/

Estratto dall'Ortofoto 2024 di proprietà della Regione Autonoma Valle d'Aosta – licenza [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.it) – modificata (ricampionata, ritagliata e compressa per la visualizzazione 3D).

Uso personale, non commerciale. Le tavole originali (1:5.000, 0,2 m) non sono in questo repository.

## Struttura

- `orto.json`: indice. `levels[k]` ha, per ogni gruppo di 16×16 tasselli (`ax_ay`), una maschera di 256 bit in esadecimale con i tasselli presenti (stesso schema di `manifest.json` di vda-3d).
- `k/ax_ay/tx_ty.avif`: un'immagine di 256×256 pixel per il tassello di terreno `(k, tx, ty)` di vda-3d (UTM 32N ED50, EPSG:23032), allineata ai suoi nodi: il pixel misura metà del passo dei nodi del livello (livello 9 = 1 m, livello 10 = 0,5 m). Trasparente dove la foto manca.
- Livelli 0–9 su tutta la regione; livelli 10 (0,5 m) e 11 (0,25 m) dove il terreno ha i livelli 10–11 (fondovalle e corsi d'acqua).

Elaborazione (GitHub Actions in vda-3d): `tools/orto_reduce.sh` (tavola → 0,5 m; 0,25 m per le 212 tavole dei fondovalle) e `tools/orto_tiles.py` (piramide AVIF).
