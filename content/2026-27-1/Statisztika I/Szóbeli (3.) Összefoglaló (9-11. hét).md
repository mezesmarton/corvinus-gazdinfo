---
title: Szóbeli (3.) Összefoglaló (9-11. hét)
course: Statisztika I.
tags:
  - statisztika
  - szobeli
  - vizsga
  - parcialis-korrelacio
  - indexszamitas
  - standardizalas
  - idosorok
---

> [!abstract] Rövid összefoglaló
> Ez a jegyzet a **Statisztika I.** 9–11. hetének teljes anyagát foglalja össze a 3. szóbeli vizsgára (parciális korreláció, indexszámítás, standardizálás, idősorelemzés). Kiemelten kezeli az elméleti indoklásokat, a pontos szóbeli értelmezéseket, valamint a gyakorlás során felmerült leggyakoribb számolási és fogalmi buktatókat. A cél egy 8–10 perc alatt átfutható, vizsgakész összefoglaló.

---

## 🎯 A szóbeli felépítése és személyes túlélőtippek

A vizsga **10 pontos**, időkerete **10 perc** (2 képernyős környezet, a képleteket/műveleteket elég lediktálni az Excelbe, a kérdések sorrendje szabadon választható).

| Feladattípus | Pontszám | Fókusz |
| :--- | :---: | :--- |
| Kifejtős elméleti kérdés | 1 pont | Összefüggések, módszerek összevetése |
| Hármas villámkérdés | 3 × 1 pont | Igaz/Hamis indoklással, mondatbefejezés |
| Parciális korreláció + Indexszámítás | 1 pont | Számolás lediktálása + gyors értelmezés |
| **Standardizálás** | **3 pont** | Legnagyobb súlyú rész! Tábla, felbontás, értelmezés |
| **Idősorok** | **2 pont** | Átlagok, dekompozíció, előrejelzés |

> [!danger] A 4 legfontosabb személyes buktató (ezekre figyelj a legjobban!)
> 1. **Standardizálásnál TILOS a „létszám” szó!** Az összetételhatást ($K''$, $I''$) mindig az eltérő **összetétel / megoszlás** okozza, soha nem a létszám nagysága.
> 2. **Multiplikatív szezonindexek:** A tisztított szezonindexek **számtani átlaga 1** (4 negyedévnél az összegük 4), **NEM a szorzatuk 1!**
> 3. **Multiplikatív idősor műveletei:** Kiigazítás = **osztás** ($y / s^*$), véletlen hatás = **osztás** ($\text{SA} / \hat{y}$, SOHA nem $y / \hat{y}$ és nem kivonás!), előrejelzés = a trendet a végén **meg kell szorozni** $s^*_j$-vel!
> 4. **Tartam vs. állapot I. negyedévben:** Tartam idősorból az áprilisi adatot **ki kell hagyni** (csak 3 hónap), állapot idősor kronologikus átlagához viszont **kell az április 1-jei adat** is!

---

## 1. Parciális korreláció (9. hét)

> [!definition] Parciális korrelációs együttható ($r_{Y1 \cdot 2}$)
> Két mennyiségi változó ($Y$ és $X_1$) közötti **közvetlen (tiszta) lineáris kapcsolat** irányát és szorosságát méri úgy, hogy **mindkét változóból** kiszűri az összes többi magyarázó változó ($X_2, \dots, X_k$) hatását.

### Számítása inverz korrelációs mátrixból ($R^{-1}$)
Ha az Excelben megkapjuk a korrelációs mátrix inverzét ($R^{-1}$), amelynek elemei $r^{ij}$, akkor a parciális korreláció:

$$r_{ij \cdot \text{tobbi}} = \frac{-r^{ij}}{\sqrt{r^{ii} \cdot r^{jj}}}$$

> [!warning] Előjelcsapda!
> A számlálóban **mínusz jel** áll ($-r^{ij}$)! Ha az inverz mátrixban negatív szám van, akkor a parciális korreláció **pozitív** lesz; ha pozitív szám van ott, akkor **negatív** lesz!

> [!example] Látszólagos kapcsolat (Spurious correlation)
> A fagylaltfogyasztás ($Y$) és a napszemüveg-eladás ($X_1$) közötti egyszerű korreláció nagyon erős ($r_{Y1} = 0,88$). A hőmérséklet ($X_2$) hatását kiszűrve azonban $r_{Y1 \cdot 2} = 0,114$, azaz nincs érdemi közvetlen kapcsolat: a látszólagos összefüggést a közös háttérváltozó (hőmérséklet) okozta.

---

## 2. Indexszámítás és Nemzetközi indexek (9. hét)

Az indexszámítás heterogén termékkosarak (pl. alma + cipő) átlagos ár-, volumen- és értékváltozását méri.

### A három alapindex és a tényezőpróba

| Index neve | Jelölés | Képlet (aggregátumokkal) | Mit tart rögzítve (súlyozás)? |
| :--- | :---: | :---: | :--- |
| **Értékindex** | $I_v$ | $\frac{\sum q_1 p_1}{\sum q_0 p_0}$ | Mindkettő változik (teljes bevétel/forgalom) |
| **Laspeyres árindex** | $I_{p0}$ | $\frac{\sum q_0 p_1}{\sum q_0 p_0}$ | Bázisidőszaki mennyiségek ($q_0$) |
| **Paasche árindex** | $I_{p1}$ | $\frac{\sum q_1 p_1}{\sum q_1 p_0}$ | Tárgyidőszaki mennyiségek ($q_1$) |
| **Laspeyres volumenindex** | $I_{q0}$ | $\frac{\sum q_1 p_0}{\sum q_0 p_0}$ | Bázisidőszaki árak ($p_0$) |
| **Paasche volumenindex** | $I_{q1}$ | $\frac{\sum q_1 p_1}{\sum q_0 p_1}$ | Tárgyidőszaki árak ($p_1$) |
| **Fisher-index** | $I_p^F, I_q^F$ | $\sqrt{I_{p0} \cdot I_{p1}}$ | Laspeyres és Paasche mértani átlaga |

* **Tényezőpróba (szorzatösszefüggések):**
  $$I_v = I_{p0} \cdot I_{q1} = I_{p1} \cdot I_{q0} = I_p^F \cdot I_q^F$$

> [!tip] Értékváltozás abszolút felbontása (Ft-ban / Mrd Ft-ban)
> Ha a kérdés azt firtatja, hány Ft-tal változott a forgalom az árak vagy a volumen miatt, **mindig az aggregátumok különbségét** vedd!
> * Teljes értékváltozás: $\Delta V = \sum q_1 p_1 - \sum q_0 p_0$
> * Árhatás (Paasche-súlyozással): $\Delta V_{p1} = \sum q_1 p_1 - \sum q_1 p_0$
> * Volumenhatás (Laspeyres-súlyozással): $\Delta V_{q0} = \sum q_1 p_0 - \sum q_0 p_0$

> [!warning] Bortkiewicz-összefüggés (Szóbeli kedvenc!)
> Megmutatja, hogyan viszonyul egymáshoz a Paasche- és a Laspeyres-index:
> * Ha az egyedi árindexek ($i_p$) és volumenindexek ($i_q$) között **negatív** a korreláció (normál javaknál: ami drágul, abból kevesebbet vesznek) $\implies I_{p1} < I_{p0}$.
> * Ha **pozitív** a korreláció $\implies I_{p1} > I_{p0}$.
> * **Mikor egyenlő ($I_{p1} = I_{p0}$)?** Három esetben: (1) az $i_p$-k egyformák, (2) az $i_q$-k egyformák, vagy (3) **nincs sztochasztikus kapcsolat** ($r = 0$) az egyedi ár- és volumenindexek között.

### Nemzetközi indexek (eltérő valutájú országok)

> [!danger] Értékindex eltérő valutánál
> Eltérő valutájú országok között az **értékindex ($I_v$) NEM értelmezhető** (nem oszthatsz forintot euróval)!

* **Vásárlóerő-paritás ($PPP$, nemzetközi árindex):** Megmutatja, hogy **B ország 1 egységnyi valutája hány A országbeli valutát ér** az adott fogyasztási kosárra nézve.
  $$PPP_F(A/B) = \sqrt{\frac{\sum q_A p_A}{\sum q_A p_B} \cdot \frac{\sum q_B p_A}{\sum q_B p_B}}$$
* **Árszínvonal-index ($PLI$):** A $PPP$ és a hivatalos valutaárfolyam ($ER$) hányadosa:
  $$PLI(A/B) = \frac{PPP(A/B)}{ER(A/B)}$$
  *Értelmezés:* Ha $PPP(\text{HU/AT}) = 300\text{ Ft/EUR}$ és $ER = 400\text{ Ft/EUR}$, akkor $PLI = 300 / 400 = 0,75 = 75\%$, tehát Magyarországon **25%-kal alacsonyabb** az árszínvonal, mint Ausztriában.

---

## 3. Standardizálás és Simpson-paradoxon (10. hét)

> [!definition] Simpson-paradoxon
> Az a jelenség, amikor egy összetett mutató (pl. átlagbér, halálozási arány, felvételi arány) **minden egyes részsokaságban** egy adott irányú eltérést mutat két sokaság között, de **összességében (a fősokaságra nézve)** épp az ellenkező irányú különbség jelenik meg. Oka a két sokaság **eltérő belső összetétele (megoszlása)**.

> [!cite] Klasszikus példák az óráról
> * **Bányász vs. pap halálozás:** A papok átlagos halálozási aránya magasabb, mint a bányászoké, pedig minden korcsoportban a bányászok halandósága rosszabb – mert a papok korösszetétele jóval idősebb.
> * **Berkeley egyetemi felvételi:** Összességében a férfiak nagyobb arányban jutottak be, de a legtöbb szakon a nők felvételi aránya volt magasabb – mert a nők nagyobb arányban jelentkeztek a nehezebb, alacsonyabb felvételi arányú szakokra.

### Különbségfelbontás és Hányadosfelbontás

Két sokaság (pl. $1$ és $0$, vagy $Y$ és $X$) összetett mutatójának eltérését két hatásra bontjuk: **részhatásra** (a csoportokon belüli mutatók eltérése) és **összetételhatásra** (a csoportok megoszlásának eltérése).

| Szempont | Különbségfelbontás ($1 - 0$) | Hányadosfelbontás ($1 / 0$) |
| :--- | :--- | :--- |
| **Összhatás** | $K = \bar{V}_1 - \bar{V}_0$ | $I = \frac{\bar{V}_1}{\bar{V}_0}$ |
| **Felbontás** | $K = K' + K''$ | $I = I' \cdot I''$ |
| **Részhatás** | $K'_0 = \bar{V}_{10} - \bar{V}_0$ vagy $K'_1 = \bar{V}_1 - \bar{V}_{01}$ | $I'_0 = \frac{\bar{V}_{10}}{\bar{V}_0}$ vagy $I'_1 = \frac{\bar{V}_1}{\bar{V}_{01}}$ |
| **Összetételhatás** | $K''_1 = \bar{V}_1 - \bar{V}_{10}$ vagy $K''_0 = \bar{V}_{01} - \bar{V}_0$ | $I''_1 = \frac{\bar{V}_1}{\bar{V}_{10}}$ vagy $I''_0 = \frac{\bar{V}_{01}}{\bar{V}_0}$ |
| **Átlagolás** | **Kitagawa-féle számtani átlag:** $K'_{\text{atlag}} = \frac{K'_0 + K'_1}{2}$ | **Mértani átlag (Fisher-típusú):** $I' = \sqrt{I'_0 \cdot I'_1}$ |
| **Mértékegység** | Eredeti mértékegység (Ft, %-pont, ezrelékpont) | Viszonyszám (%) |

> [!tip] A $45^\circ$-os egyenes (nyers vs. standardizált diagram)
> Ha a vízszintes tengelyen a **nyers**, a függőlegesen a **standardizált** (országos kormegoszlással számított) halálozási arány áll:
> * **$45^\circ$-os egyenes ALATT** (standardizált $<$ nyers): az országos átlagnál **idősebb (kedvezőtlenebb)** a megye korösszetétele.
> * **$45^\circ$-os egyenes FELETT** (standardizált $>$ nyers): az országos átlagnál **fiatalabb (kedvezőbb)** a megye korösszetétele.

### A két indexkör összekapcsolása
**Feltétele:** A termékek mennyiségei **azonos mértékegységűek és összeadhatók** ($\sum q$ értelmezhető).

$$I_v = I_p^1 \cdot I_q^0 = I'_1 \cdot I''_0 \cdot I_{\sum q}$$

* $I_p^1 = I'_1$ (a Paasche-árindex **mindig megegyezik** a részhatás-indexszel!)
* $I_q^0 = I''_0 \cdot I_{\sum q}$ (a Laspeyres-volumenindex az összetételhatás és az összmennyiség-index szorzata).

---

## 4. Idősorelemzés (11. hét)

### Tartam (flow) vs. Állapot (stock) idősorok

| Jellemző | Tartam idősor (Flow) | Állapot idősor (Stock) |
| :--- | :--- | :--- |
| **Lényege** | Egy **időszak** alatt összegyűlő folyamat („videó”) | Egy **időpontban** mért állomány („fénykép”) |
| **Összeadhatóság** | Időben **összeadható** (van értelme) | Időben **NEM adható össze** |
| **Példák** | Termelés, árbevétel, bérköltség, vendégek száma | Készlet, létszám, népesség, férőhelyek száma |
| **Átlagolás módja** | **Számtani átlag** | **Kronologikus átlag** |

$$\bar{y}_{\text{kron}} = \frac{\frac{y_1}{2} + y_2 + \dots + y_{n-1} + \frac{y_n}{2}}{n - 1}$$

### Átlagos változás és Modellek típusai
* **Változás átlagos mértéke ($\bar{d}$):** $\bar{d} = \frac{y_n - y_1}{n - 1}$ (ha az abszolút különbségek állandóak $\implies$ **lineáris trend**).
* **Változás átlagos üteme ($\bar{l}$):** $\bar{l} = \sqrt[n-1]{\frac{y_n}{y_1}}$ (ha a láncviszonyszámok állandóak $\implies$ **exponenciális trend**).
* *Fontos:* Mindkettő **csak az első és az utolsó elemet** veszi figyelembe!

> [!definition] Determinisztikus vs. Sztochasztikus modell
> * **Determinisztikus modell:** Hosszú távra alkalmazható, a véletlen szerepe **passzív** (csak hozzáadódik/rászorzódik a trendre, nem épül be a következő időszakba).
> * **Sztochasztikus modell:** Rövid távra alkalmazható, a véletlen szerepe **aktív** (egy véletlen sokk továbbgyűrűzik a későbbi időszakokra is).

### Trendszámítás: Analitikus trend vs. Mozgóátlagolás
* **Analitikus trend (lineáris, exponenciális):** Akkor használjuk, ha **nincsenek törések / irányváltások** az idősorban. Tömör paramétereket ad, **alkalmas előrejelzésre**.
* **Mozgóátlagolás:** Akkor használjuk, ha **törések, irányváltások** vannak. **NEM alkalmas előrejelzésre** (szóbelin ne mondd rá, hogy „előrejelzett érték”!), és az idősor két végén rövidül (páratlan $m$-nél $m-1$, páros $m$-nél $m$ adattal). Szezonalitásnál a tagszámnak ($m$) meg kell egyeznie a **periódus hosszával** (pl. negyedévesnél $m=4$, havinál $m=12$) vagy annak többszörösével.
* **Ciklikus komponens előállítása:** Az analitikus trend csak a trendet ($T$), a mozgóátlag a trendet és a ciklust együtt ($T, C$) tartalmazza. A kettő **különbsége** (additív) vagy **hányadosa** (multiplikatív) adja a tiszta ciklikus komponenst.

### Dekompozíciós modellek: Additív vs. Multiplikatív szezonalitás
Egy idősor 4 komponensből áll: **Trend ($T$), Szezonalitás ($S$), Ciklikusság ($C$), Véletlen hatás ($\varepsilon$ vagy $v$)**.

| Lépés / Tulajdonság | Additív modell ($+ / -$) | Multiplikatív modell ($\cdot / :$) |
| :--- | :--- | :--- |
| **Grafikonon** | Párhuzamos sáv (állandó abszolút kilengés) | Tölcsér alak (állandó relatív arány) |
| **Modell képlete** | $y_{ij} = \hat{y}_{ij} + s_j + \varepsilon_{ij}$ | $y_{ij} = \hat{y}_{ij} \cdot s_j^* \cdot v_{ij}$ |
| **Trend leválasztása** | $y_{ij} - \hat{y}_{ij}$ | $\frac{y_{ij}}{\hat{y}_{ij}}$ |
| **Szezonális mutató** | Szezonális eltérés ($s_j$), eredeti mértékegység | Szezonindex ($s_j^*$), viszonyszám (%) |
| **Tisztítás (korrekció)** | Összegük és átlaguk **0** ($\bar{s} = 0$) | Átlaguk **1** ($\bar{s}^* = 1$, 4 névnél összeg = 4) |
| **Szezonális kiigazítás (SA)** | $\text{SA} = y_{ij} - s_j$ | $\text{SA} = \frac{y_{ij}}{s_j^*}$ |
| **Véletlen hatás** | $\varepsilon_{ij} = \text{SA} - \hat{y}_{ij}$ | $v_{ij} = \frac{\text{SA}}{\hat{y}_{ij}}$ |
| **Előrejelzés ($t+k$)** | $\hat{y}_{t+k} + s_j$ | $\hat{y}_{t+k} \cdot s_j^*$ |

> [!tip] Szezonális kiigazítás értelmezése
> A szezonálisan kiigazított adat (**SA**) kiszűri a rendszeres szezonhatást, így különböző évszakok/hónapok közvetlenül összehasonlíthatók vele. Már csak a **trend és a véletlen hatás** együttesét tartalmazza ($\hat{y} + \varepsilon$ vagy $\hat{y} \cdot v$).

---

## 🧠 Vizsgaszerű villámkérdések (Önellenőrzés)

> [!faq]- Igaz vagy Hamis? A parciális korrelációs együttható ($r_{Y1 \cdot 2}$) kizárólag az eredményváltozóból ($Y$) szűri ki az $X_2$ változó hatását.
> **Hamis.** A parciális korrelációs együttható **mindkét vizsgált változóból** ($Y$-ból és $X_1$-ből is) kiszűri az összes többi magyarázó változó ($X_2$) hatását.

> [!faq]- Mikor egyezik meg pontosan a Laspeyres- és a Paasche-féle árindex ($I_{p0} = I_{p1}$)?
> A Bortkiewicz-összefüggés értelmében három esetben: (1) ha az egyedi árindexek ($i_p$) egyformák, (2) ha az egyedi volumenindexek ($i_q$) egyformák, vagy (3) ha **nincs sztochasztikus kapcsolat** ($r = 0$) az egyedi ár- és az egyedi volumenindexek között.

> [!faq]- Egy két telephelyet összehasonlító bérelemzésben (A − B irányban) $K = +40\text{ ezer Ft}$, $K' = +25\text{ ezer Ft}$, $K'' = +15\text{ ezer Ft}$. Hogyan értelmezed szóbelin a $K'' = +15\text{ ezer Ft}$-ot?
> Az A telephelyen az átlagbér önmagában **15 ezer Ft-tal magasabb** a dolgozók kedvezőbb **összetétele (megoszlása)** miatt (pl. magasabb a jobban kereső szellemi dolgozók részaránya) – *soha nem a létszám miatt!*

> [!faq]- Egy 2024–2025-ös negyedéves multiplikatív idősorban ($t = 1 \dots 8$) a trend $\hat{y}_t = 50 + 5t$, a II. negyedéves szezonindex $s^*_{II} = 1,10$, a IV. negyedéves $s^*_{IV} = 0,80$. Hogyan számolsz előrejelzést 2026. II. negyedévére?
> Mivel 2025. IV. negyedév $t = 8$, ezért 2026. II. negyedév $t = 10$. Először kiszámoljuk a trendet: $\hat{y}_{10} = 50 + 5 \cdot 10 = 100$. Ezután **megszorozzuk** a II. negyedéves szezonindexszel: $100 \cdot 1,10 = 110$.

> [!faq]- Egy havi adatokból álló idősoron 12 tagú (páros) mozgóátlagolást végzünk. Hány adattal lesz rövidebb a trendidősor, és miért nem alkalmas ez a módszer közvetlen előrejelzésre?
> Páros tagszám ($m = 12$) esetén pontosan **$m = 12$ adattal** (elöl 6, hátul 6) lesz rövidebb az idősor. Mivel a mozgóátlagolás nem ad analitikus függvényegyenletet (tömör paramétereket), és épp az idősor legvégén maradnak ki adatok, közvetlen előrejelzésre nem alkalmas.