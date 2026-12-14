# Gran Premio di Napoli

**Ricostruzione 3D dei circuiti automobilistici di Napoli, da guidare direttamente nel browser.**

Il progetto ricostruisce due tracciati storici della città:

- **Lungomare Caracciolo** (1.275 m, 7 chicane, Rotonda Diaz) con una **Fiat 127 in livrea SSC Napoli**;
- il **Circuito di Posillipo** (5,13 km: Viale Virgilio, Parco Virgiliano, discesa di Coroglio verso Nisida, Via Boccaccio, Via Manzoni, Via Petrarca) in **tre epoche**:
  - **1937**, Coppa Principessa di Piemonte: Alfa Romeo 12C-36 di Nuvolari e Farina, in bianco e nero come un cinegiornale, con la torretta razionalista dei cronometristi;
  - **1955**, VII Gran Premio di Napoli: Lancia D50 di Alberto Ascari, luce del tramonto, pini e mura di tufo giallo;
  - **2026**, circuito cittadino moderno: Ferrari SF-26 con aerodinamica attiva, barriere TecPro e paddock.

Tutto è generato dal codice (auto, tracciato, altimetria, vegetazione, cielo), senza motori grafici o librerie 3D esterne. Ogni circuito è un unico file `index.html` in WebGPU. Ci sono quattro profili grafici, da "Molto bassa" (pensato per un portatile con APU del 2014) ad "Alta" (PBR completo), e un caricatore di modelli `.glb` per usare mesh fotogrammetriche locali.

Il progetto è nato e cresce in **Google AI Studio**.

## Giocare

Serve **Chrome** o **Edge** su computer, con WebGPU attivo.

- Apri `index.html` (la pagina di partenza) e scegli il circuito.
- Oppure apri direttamente [`napoli/index.html`](napoli/index.html) (Lungomare) o [`posillipo/index.html`](posillipo/index.html) (Posillipo).

Per provarlo con un piccolo server locale:

```bash
npm install
npm start        # poi apri http://localhost:3000
```

## Struttura

| Cartella o file | Cosa contiene |
|---|---|
| `index.html` | Pagina di partenza con i circuiti, le epoche e i profili grafici |
| `napoli/` | Lungomare Caracciolo con la Fiat 127. Il codice leggibile è in `napoli/source/` |
| `posillipo/` | Circuito di Posillipo nelle tre epoche, con il caricatore `.glb`. Codice in `posillipo/source/` |
| `public/assets/`, `assets/` | Immagini storiche di riferimento (cartoline, foto delle auto e del circuito) |
| `fable/`, `opus/`, `astra/`, `pedidos/` | Il progetto originale da cui sono partito (vedi sotto), lasciato intatto |
| `*.test.mjs` | Test: tracciato chiuso e senza incroci, altimetria, fisica delle tre auto, profili grafici, parser `.glb` |

Per ricostruire i file `index.html` dal codice sorgente e lanciare i test:

```bash
npm run build
npm test
```

## Crediti

Questo progetto parte da **[Uno com escada](https://github.com/viktorkav/uno-com-escada)** di **[ViktorKav](https://github.com/viktorkav)**: una Fiat Uno con una scala sul tetto da guidare su un circuito, in tre versioni scritte da tre modelli di IA (Claude Fable 5.2, Claude Opus 5.5 e GPT-6.2 Astra) a partire dalla stessa richiesta. Il motore WebGPU, la struttura in un solo file HTML e il metodo di lavoro vengono da lì. Il video che lo spiega è sul canale [ViktorKav](https://www.youtube.com/@vkav), e il materiale di supporto è su [viktorkav.com.br/apoio/uno-com-escada](https://viktorkav.com.br/apoio/uno-com-escada/).

Le tre versioni originali sono ancora nelle cartelle `fable/`, `opus/` e `astra/`, e le richieste originali in `pedidos/`. Il modello di richiesta a sua volta viene da [Abyssal Garden](https://github.com/Noniv/abyssal-garden) di Noniv.

Quello che ho aggiunto io: i due circuiti napoletani, le tre epoche di Posillipo con le loro auto, le ricostruzioni storiche, i profili grafici per computer poco potenti, il caricatore `.glb`, la pagina di partenza, il server e i test.

## Licenza

[PolyForm Noncommercial 1.0.0](LICENSE.md), la stessa del progetto originale: libero di usarlo, studiarlo, modificarlo e condividerlo, ma non a scopo commerciale.

Required Notice: Copyright (c) 2026 ViktorKav (https://github.com/viktorkav/uno-com-escada)
