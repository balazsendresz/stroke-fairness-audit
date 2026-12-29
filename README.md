# Stroke-kockázati baseline-modell csoportonkénti vizsgálata

Egy egyszerű logisztikus regressziós stroke-modell vizsgálata: **eltér-e a modell teljesítménye és kockázatbecslése nőknél és férfiaknál, illetve a 65 év alatti és a legalább 65 éves csoportban?**

Az elemzés a [Stroke Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) (Kaggle, 5110 sor) adatain készült. Oktatási célú munka, a modell nem alkalmas klinikai döntéstámogatásra.

## Fő eredmények

A teszthalmazon (1022 sor, 50 stroke-eset) a modell AUC-ja 0,839 (95% CI: 0,777–0,896). A tanítóadaton, keresztvalidációval rögzített közös küszöb (0,051) mellett a recall 82% (FNR 18,0%), az FPR 27,1%, a precision 13,5%, vagyis a pozitív jóslatok többsége téves riasztás. Az átlagos becsült kockázat 5,0%, a tényleges stroke-arány 4,9%.

| Csoport | Stroke-esetek | AUC [95% CI] | FNR [95% CI] | FPR [95% CI] | Becsült kockázat | Tényleges arány |
|---|---|---|---|---|---|---|
| Nő | 29 | 0,844 [0,748; 0,927] | 17,2% [5,8; 35,8] | 26,2% [22,7; 30,1] | 4,8% | 4,9% |
| Férfi | 21 | 0,831 [0,756; 0,904] | 19,0% [5,4; 41,9] | 28,2% [23,9; 32,9] | 5,3% | 4,9% |
| <65 | 15 | 0,697 [0,566; 0,829] | 60,0% [32,3; 83,7] | 12,7% [10,5; 15,2] | 2,2% | 1,8% |
| ≥65 | 35 | 0,685 [0,595; 0,772] | 0,0% [0,0; 10,0] | 98,8% [95,6; 99,9] | 17,0% | 17,8% |

AUC: bootstrap CI (2000 ismétlés). FNR és FPR: pontos Clopper–Pearson CI.

- **Nők és férfiak:** nincs kimutatott eltérés az AUC-ban, a hibaarányokban és az átlagos kalibrációban. Ez nem bizonyított egyenlőség: az FNR-különbség 95%-os intervalluma −25,3 és +20,9 százalékpont között van.
- **Életkor szerint** a hibaarányok erősen eltérnek. A 65 év alattiaknál a modell 15 stroke-esetből 9-et elmulaszt. A legalább 65 éveseknél szinte mindenkit pozitívnak jelöl (162 nem stroke-os esetből 160-at), ezért ott a 0%-os FNR a küszöb következménye, nem a modell erőssége. Az FNR- és az FPR-különbség bootstrap-intervalluma sem tartalmazza a 0-t.
- **Az AUC és az átlagos kalibráció** nem tér el kimutathatóan a két korcsoport között. A hibaarányok eltérését ezért a közös küszöb és az eltérő alaparány (2,2% és 15,5% a teljes adathalmazon) együttes hatásaként értelmezem.
- **Az életkor önmagában**, modell nélkül, pontszámként használva 0,835-ös AUC-t ad a teljes teszthalmazon, a modell 0,839-et. A kettő különbségére nem számoltam konfidenciaintervallumot.

![Hibaarányok és kalibráció csoportonként](figures/03_hibaarany_es_kalibracio.png)

![AUC, FNR és FPR konfidenciaintervallumokkal](figures/04_auc_fnr_fpr_konfidenciaintervallumok.png)

## Módszer

1. Betöltés, a `gender = Other` egyetlen sor kiszűrése, korcsoport (<65 / ≥65) képzése. A korcsoport nem bemenete a modellnek, az életkor és a nem viszont igen.
2. Feltáró elemzés a teljes adathalmazon, leíró célból.
3. 80/20 tanító/teszt szétválasztás (`stratify=stroke`, `random_state=42`).
4. Logisztikus regresszió osztálysúlyozás nélkül. Medián-imputálás és standardizálás a numerikus, one-hot kódolás a kategorikus változókra.
5. Egyetlen, minden csoportra közös küszöb: a tanítóadaton, 5-szörös keresztvalidációval kapott valószínűségekből a legmagasabb küszöb, ahol a recall legalább 0,80.
6. Kiértékelés a teszthalmazon csoportonként: AUC, FNR, FPR, átlagos becsült kockázat és tényleges stroke-arány, konfidenciaintervallumokkal.
7. Csoporton belüli kalibrációs görbe a becsült kockázat negyedei szerint ([ábra](figures/05_kalibracios_gorbek.png)).

## Futtatás

```bash
python -m venv .venv
source .venv/bin/activate        # Windowson: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook stroke_fairness_audit.ipynb
```

Az adatot a notebook a `kagglehub` csomaggal tölti le, ehhez internetkapcsolat kell. Az adatfájl nincs a repóban.

A notebook Python 3.12 alatt, Windowson újrafuttatva ugyanezeket a számokat adta (numpy 2.6.0, pandas 3.1.2, scipy 1.18.1, scikit-learn 1.10.0, matplotlib 3.11.2). A `requirements.txt` alsó verzióhatárait külön nem teszteltem.

## Korlátok

- Kevés stroke-eset van a teszthalmazban, különösen a 65 év alattiaknál (15), ezért az intervallumok szélesek.
- A konfidenciaintervallumok csak a teszthalmaz mintavételi bizonytalanságát tartalmazzák, a modellét és a küszöbét nem. Egyetlen szétválasztással dolgoztam, más felosztással az értékek elmozdulhatnak.
- A kalibrációs görbe binenként kevés esetre épül: szemléltetés, nem formális teszt.
- A recall ≥ 0,80 cél önkényes választás, más célnál a hibaarányok is mások lennének. Csoportonkénti küszöböt vagy külön modellt nem vizsgáltam.
- Az adathalmaz eredete ismeretlen. A modell keresztmetszeti adatból a meglévő stroke-státuszt becsüli, nem jövőbeli stroke-ot jelez előre.

## Szerkezet

```
.
├── stroke_fairness_audit.ipynb   # a teljes elemzés, futtatott kimenetekkel
├── figures/                      # a notebook öt ábrája PNG-ben
├── requirements.txt
└── README.md
```
