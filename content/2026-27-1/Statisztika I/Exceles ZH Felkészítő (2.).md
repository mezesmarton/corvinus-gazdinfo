---
title: Második negyedéves Exceles ZH Felkészítő
course: Statisztika I.
tags:
  - statisztika
  - ZH2
  - excel
  - adatelemzés
  - konzultáció
  - korreláció
  - indexszámítás
  - standardizálás
  - idősorok
---

> [!abstract] Rövid összefoglaló
> Ez a jegyzet a Statisztika I. második negyedéves (7–11. heti) gyakorlati, Excel-alapú zárthelyi dolgozatának teljes anyagát dolgozza fel a tanári konzultáció és a gyakorló feladatsor alapján. Részletesen végigveszi mind az 5 várható feladattípust (vegyes kapcsolat, korreláció és parciális korreláció, standardizálás és a két indexkör, indexszámítás, idősorok), bemutatva a pontos Excel-lépéseket, a rutin táblázatokat és a pontvesztést okozó értelmezési buktatókat.

---

## 🎓 A Tanár aranyszabályai: Így néz ki a 2. ZH!

> [!tip] A ZH szerkezete és stratégiája
> * **Feladatok száma:** 4–5 feladatra kell számítani, jellemzően időrendben haladva a 7–11. hét anyagán (vegyes kapcsolat → korreláció/regresszió/parciális korreláció → standardizálás → indexszámítás → idősor).
> * **Irányított kérdések:** A ZH-ban a kérdések konkrétak és irányítottak lesznek (nem neked kell kitalálni a semmiből, hogy mit számolj, de fel kell ismerned, melyik mutatóra kérdez rá a szöveg).
> * **Képletgyűjtemény:** Használható! Érdemes kinyomtatva magaddal vinni.
> * **Rutin vs. Értelmezés:** A mechanikus számításokon (Pivot táblák, $2 \times 2$-es standardizálási és index-táblák) nem szabad pontot veszteni – a valódi különbséget a pontos, szövegkörnyezetbe helyezett értelmezések adják.

> [!danger] Kötelező Excel-szabályok a ZH-n!
> 1. **MINDIG linkelj (hivatkozz) a cellákra!** Soha ne írj be kézzel leolvasott számot egy válaszcellába! Ha félrenézel egy sort és kézzel írod be a számot, a tanár nem látja, honnan vetted, így nem tud részpontot adni.
> 2. **Figyeld a zárójelek színét!** Hosszabb képleteknél (pl. külső variancia, $s_e$) addig zárd a zárójeleket, amíg az utolsó újra **fekete** nem lesz.
> 3. **Pivot táblában MINDIG `SZÓRÁS.P`!** Soha ne a sima (mintabeli) szórást válaszd a kimutatásban, hanem a sokasági `SZÓRÁS.P` értéket.

> [!cite] Tanári bölcsesség a konzultációról
> „Ez az, amin nem kéne pontot vesztenetek. A kétszer kettes táblázat annyira rutin, hogy ahol pontot szabad veszíteni, az az értelmezés – a számoláson nagyon nem szabad.”

---

## 1. Feladat: Részsokasági mutatók és Vegyes kapcsolat (7. hét)

**Honnan ismered fel?** Az adatsorban egy **minőségi ismérv** (pl. autók állapota) és egy **mennyiségi ismérv** (pl. vételár) szerepel.

> [!definition] Részsokasági szórások és a vegyes kapcsolat mutatói
> * **Teljes eltérés / Teljes szórás ($\sigma$):** Az egyes adatok átlagosan mennyivel térnek el a fősokaság főátlagától ($\overline{Y}$).
> * **Belső szórás ($\sigma_B$):** Az egyes adatok átlagosan mennyivel térnek el a **saját csoportjuk részátlagától** ($\overline{Y}_j$).
> * **Külső szórás ($\sigma_K$):** Az egyes csoportok **részátlagai** átlagosan mennyivel térnek el a **teljes (fő)átlagtól** ($\overline{Y}$).
> * **Varianciák összefüggése:**
> $$\sigma^2 = \sigma_B^2 + \sigma_K^2$$
> * **Variancia-hányados ($H^2$):** A magyarázó erő (PRE-elvű mutató), százalékosan értelmezhető:
> $$H^2 = \frac{\sigma_K^2}{\sigma^2} = \frac{SSK}{SST}$$
> * **Szóráshányados ($H$):** A kapcsolat **szorosságának** mérőszáma ($0 \le H \le 1$):
> $$H = \sqrt{H^2} = \frac{\sigma_K}{\sigma}$$

> [!done] 💡 Érthető magyarázat: Külső vs. Belső szórás
> Képzeld el, hogy autók árát nézed állapot szerint (újszerű, normál, sérült).
> * A **belső szórás** azt méri, hogy *egy csoporton belül* (pl. csak a normál állapotú autók között) mennyire szórnak az árak.
> * A **külső szórás** azt méri, hogy maguk a *csoportátlagok* (újszerű átlag, normál átlag, sérült átlag) mennyire térnek el az összes autó közös átlagárától. Ha minden állapotnál ugyanannyi lenne az átlagár, a külső szórás $0$ lenne — vagyis az állapot nem befolyásolná az árat!

### Exceles megoldási menetrend
1. **Kimutatás (Pivot tábla) készítése:**
   * **Sorok:** a minőségi ismérv (pl. `Állapot`).
   * **Értékek:** húzd be a mennyiségi ismérvet (pl. `Vételár`) **háromszor**, és állítsd át őket sorban: **Darab** ($N_j$), **Átlag** ($\overline{Y}_j$), **Szórás (`SZÓRÁS.P`)** ($\sigma_j$).
   * A kimutatás *Végösszeg* sorában azonnal megkapod az $N$-et, a főátlagot ($\overline{Y}$) és a teljes szórást ($\sigma$).
2. **Külső szórás ($\sigma_K$) kiszámítása:**
   * Képlet: `=GYÖK(SZUM(Darab_oszlop * (Részátlag_oszlop - Főátlag_cella)^2) / Összes_darab_cella)`
   * *(Tipp: A tanár javasolja, hogy a Végösszeg sor celláit ne rákattintással – ami hosszú `KIMUTATÁSADATOT.VESZ` függvényt generál –, hanem kézzel beírt cellahivatkozással, pl. `G31`, `F31` add meg!)*
3. **Szóráshányados ($H$) kiszámítása:**
   * Ha már megvan a $\sigma_K$ és a Pivot alján a $\sigma$, egyszerűen: `=Külső_szórás / Teljes_szórás`.

> [!warning] Tipikus ZH-kérdések és pontos válaszok
> * **„Pusztán a külső szórás alapján állítható-e, hogy van kapcsolat?”**
>   * **Válasz:** **Igen**, mert függetlenség esetén minden részátlag megegyezne a főátlaggal, így a külső szórás értéke **0 lenne**. Mivel $\sigma_K > 0$, biztosan létezik kapcsolat.
> * **„Határozza meg a kapcsolat szorosságát mérő mutatót!”**
>   * **Vigyázat!** Ez a **szóráshányados ($H$)**, NEM a variancia-hányados ($H^2$)!
>   * **Értékelési határok:** $0 - 0,3$ gyenge; $0,3 - 0,7$ közepesen szoros; $0,7 - 1$ szoros kapcsolat.
> * **Ha a magyarázó erőt ($H^2$) kérdezi:** Százalékban értelmezd! Pl. $H = 0,498 \Rightarrow H^2 \approx 25\%$: *„Az autók állapota 25%-ban magyarázza a vételárak szóródását (vagy 25%-kal csökkenti a bizonytalanságunkat a vételár becslésekor).”*

---

## 2. Feladat: Korreláció, Regresszió és Parciális korreláció (8–9. hét)

**Honnan ismered fel?** Kettő (vagy több) **mennyiségi ismérv** szerepel (pl. informatika pontszám, statisztika pontszám, tanulmányi átlag).

### Összehasonlítás: Hányados ($\eta$) vs. Együttható ($r$)

> [!danger] Ne keverd össze a két nevet!
> A tanár külön kiemelte, hogy a ZH-n nagyon figyelj a megfogalmazásra:
> * **Determinációs HÁNYADOS** = $\eta^2$ (Pivot táblás, osztályközösített módszer)
> * **Determinációs EGYÜTTHATÓ** = $R^2$ (Lineáris korreláció négyzete: $r^2$)

| Szempont | Korrelációs / Determinációs **hányados** ($\eta, \eta^2$) | Korrelációs / Determinációs **együttható** ($r, R^2$) |
| :--- | :--- | :--- |
| **Elv** | Az $X$ ismérvet osztályközökbe soroljuk (Pivot: *Csoportosítás*), és vegyes kapcsolatként számoljuk: $\eta^2 = \frac{\sigma_K^2}{\sigma^2}$. | Közvetlenül az egyedi $(X_i, Y_i)$ értékpárokból számoljuk lineáris kapcsolat feltételezésével. |
| **Excel képlet** | Pivot tábla + külső variancia / teljes variancia | `=KORREL(X_tartomány; Y_tartomány)` és `=r^2` |
| **Szimmetria** | Nem szimmetrikus ($\eta_{Y\|X}^2 \ne \eta_{X\|Y}^2$). | **Szimmetrikus** ($r_{XY} = r_{YX}$), a `KORREL` függvényben mindegy a sorrend! |
| **Hátrány / Előny** | **Függ a csoportosítástól!** (Ha nem csoportosítasz, 1 fős csoportoknál 0 a szórás $\Rightarrow$ hamis $\eta = 1$). | Nem függ csoportosítástól, előjele az irányt is mutatja ($-1 \le r \le 1$). Csak lineáris kapcsolatot mér! |

> [!tip] Értelmezés ok-okozati kapcsolat hiányában
> Ha két változó között nincs egyértelmű ok-okozati kapcsolat (pl. informatika és statisztika pontszám), $R^2$ értelmezésénél szebb azt mondani:
> *„Az informatika pontszám ismerete **67%-kal csökkenti a bizonytalanságunkat** a statisztika pontszám becslésekor.”*
> A korrelációs együtthatót ($r$) mindig tedd szövegkörnyezetbe: *„Szoros, egyirányú kapcsolat van, azaz igen jellemzően azok a hallgatók, akik informatikából magasabb pontszámot értek el, statisztikából is magasabb pontot szereztek.”*

### Parciális korreláció (Látszólagos kapcsolat kiszűrése)

> [!definition] Parciális korrelációs együttható ($r_{Y1.2}$)
> Az $Y$ és $X_1$ változók közötti **közvetlen** lineáris kapcsolat szorosságát és irányát méri úgy, hogy mindkettőből **kiszűri a többi magyarázó változó** ($X_2$, pl. tanulmányi átlag/szorgalom) hatását:
> $$r_{Y1.2} = \frac{-q_{Y1}}{\sqrt{q_{YY} \cdot q_{11}}}$$
> ahol $q_{ij}$ a korrelációs mátrix inverzének ($R^{-1}$) elemei.

#### Exceles lépések (rutin!)
1. **Korrelációs mátrix ($R$) felépítése:**
   * Sorokba és oszlopokba írd fel a változókat (szokás elölre venni az $Y$-t, pl. `Stat`, `Info`, `Átlag`).
   * A főátlóba írj `1`-eseket.
   * A főátló feletti (vagy alatti) cellákba számold ki a páronkénti korrelációkat `=KORREL(...)` függvénnyel, majd **tükrözd át** a másik oldalra (`=cella`), hogy teljes, szimmetrikus $3 \times 3$-as mátrixod legyen.
2. **Inverz mátrix ($Q = R^{-1}$) kiszámítása:**
   * Használd az `=INVERZ.MÁTRIX(R_mátrix_tartomány)` függvényt.
3. **Parciális korreláció kiszámítása:**
   * Képlet: `=-q_Y1 / GYÖK(q_YY * q_11)` (figyelj a mínusz előjelre a számlálóban!).

> [!danger] A konzultáció legnagyobb csapdája!
> Ha a ZH-n megkérdezi: *„Hány százalékban csökkenti a bizonytalanságunkat az informatika pontszám ismerete a statisztika pontszám becslésekor?”*, akkor **MINDIG a kétváltozós $R^2$-et** (a példában 67%-ot) kell megadni, **NEM** a parciális korreláció négyzetét (20%-ot)!
> **Miért?** Mert a bizonytalanságcsökkenés nem ok-okozati kérdés: ha tudom az infó pontszámodat, az minden áttételes csatornán (pl. a szorgalmadon) keresztül is segít megtippelni a statisztika pontszámodat.

---

## 3. Feladat: Standardizálás és a Két indexkör összefüggése (10. hét)

**Honnan ismered fel?**
* Ha egy **átlag** vagy **intenzitási viszonyszám** változását kell hatásokra bontani (pl. *„Hogyan változott az átlagkereset, és milyen hatások jelentek meg benne?”*) $\Rightarrow$ **Standardizálás** ($B$ és $V$).
* Ha egy **összesített érték** változását kérdezi (pl. *„Hogyan változott az összes kifizetett bér?”*) $\Rightarrow$ **Indexszámítás** ($I_v$), összekapcsolva a standardizálással!

> [!done] 💡 Érthető magyarázat: Mi a $B$ és mi a $V$?
> Gondolj az átlag képletére: $\text{Átlag} = \frac{\text{Összeg}}{\text{Darabszám}} = \frac{A}{B}$.
> * A **$B$** mindig a **nevező** (a létszám, darabszám, súly – amiből az összetétel/megoszlás jön).
> * A **$V$** mindig maga a **részviszonyszám** (részátlag, halálozási arány, stb.).

### Exceles megoldási menetrend
1. **Ha csak nyers egyedi adatok vannak (mint a tanáros példában):**
   * Készíts **két külön Pivot táblát** (egyiket a bázis-, másikat a tárgyidőszakra).
   * Sorokba: a csoportképző ismérv (pl. `Korosztály`).
   * Értékekbe: `Darab` ($B_0$, illetve $B_1$) és `Átlag` ($V_0$, illetve $V_1$).
2. **A rutin $2 \times 2$-es táblázat felépítése:**
   * Sorokba: $B_0$ és $B_1$ (súlyok/megoszlás).
   * Oszlopokba: $V_0$ és $V_1$ (részviszonyszámok/átlagok).
   * A négy belső cella képlete: `=SZUM(B_oszlop * V_oszlop) / Összes_B` (vagy `SZORZATÖSSZEG`-gel).
   * *(A főátlóban lévő két érték – $B_0 V_0$ és $B_1 V_1$ – pontosan a két valós főátlag!)*

| | $V_0$ (2020-as keresetek) | $V_1$ (2025-ös keresetek) | Részhatás ($K'$ / $I'$) |
| :--- | :---: | :---: | :---: |
| **$B_0$ (2020-as gárda)** | $\overline{V}_0$ (Valós 2020) | $B_0 V_1$ (Fiktív) | $K'_0$ / $I'_0$ |
| **$B_1$ (2025-ös gárda)** | $B_1 V_0$ (Fiktív) | $\overline{V}_1$ (Valós 2025) | $K'_1$ / $I'_1$ |
| **Összetételhatás ($K''$ / $I''$)** | $K''_0$ / $I''_0$ | $K''_1$ / $I''_1$ | **Teljes hatás ($K$ / $I$)** |

> [!example] Fiktív cella értelmezése (ZH-n kérdezhetik!)
> Mit jelent a $B_0 V_1$ cella (pl. 362 ezer Ft)?
> *„Ha a 2020-as tanári gárda (korösszetétel) már a 2025-ös keresetekkel dolgozott volna, akkor átlagosan 362 ezer Ft-ot kerestek volna.”*

3. **Különbség- és Hányadosfelbontás:**
   * **Különbségfelbontás ($K = K' + K''$):**
     * Részhatás ($K'$): **vízszintesen** vonod ki ($B$ fix, $V$ változik). Átlagolása: **számtani átlag** (`=ÁTLAG(K'_0; K'_1)`).
     * Összetételhatás ($K''$): **függőlegesen** vonod ki ($V$ fix, $B$ változik). Átlagolása: **számtani átlag**.
   * **Hányadosfelbontás ($I = I' \cdot I''$):**
     * Részhatás-index ($I'$): **vízszintesen** osztasz. Átlagolása: **mértani közép** (`=MÉRTANI.KÖZÉP(I'_0; I'_1)`).
     * Összetételhatás-index ($I''$): **függőlegesen** osztasz. Átlagolása: **mértani közép**.
   * **Párosítási szabály:** Ha nem az átlagolt (Kitagawa/Fisher) értékeket értelmezed, akkor **keresztben** kell párba állítani őket: $(K'_0 + K''_1 = K)$ vagy $(K'_1 + K''_0 = K)$, illetve $(I'_0 \cdot I''_1 = I)$ vagy $(I'_1 \cdot I''_0 = I)$.

> [!warning] Finom különbség az értelmezésben!
> * **Teljes hatás ($I = 1,14$):** *„Az **átlagkereset** 14%-kal nőtt 2020-ról 2025-re.”*
> * **Részhatás ($I' = 1,12$):** *„A keresetek **átlagosan** 12%-kal nőttek (az egyes korosztályokon belüli béremelések hatására).”*
> * **Összetételhatás ($I'' = 1,015$):** *„A tanári kar korösszetételének változása (elöregedése, azaz a magasabb bérű idősebb korosztályok arányának növekedése) 1,5%-kal növelte az átlagkeresetet.”*

### A két indexkör összekapcsolása (Összes kifizetett összeg)
Ha a mennyiségek összeadhatók (pl. tanárok száma), akkor az értékindex ($I_v$) három tényező szorzatára bontható:
$$I_v = I_p \cdot I_q = I' \cdot I'' \cdot I_{\sum q}$$
* $I_p = I'$: **Részhatás** (béremelés hatása).
* $I''$: **Összetételhatás** (struktúra/korösszetétel változásának hatása).
* $I_{\sum q} = \frac{\sum B_1}{\sum B_0}$: **Darabszámhatás** (létszámváltozás hatása).
*(A kettő együtt adja a volumenindexet: $I_q = I'' \cdot I_{\sum q}$.)*

---

## 4. Feladat: Indexszámítás (9. hét)

**Honnan ismered fel?** Különböző termékek (pl. borok) mennyisége ($q$) és egységára ($p$) adott két időszakban, és az árbevétel/termelési érték változását vizsgáljuk.

> [!definition] Fő indexek és a tényezőpróba
> * **Értékindex:** $I_v = \frac{\sum q_1 p_1}{\sum q_0 p_0}$
> * **Laspeyres-indexek (0-s súlyozás):** $I_p^0 = \frac{\sum q_0 p_1}{\sum q_0 p_0}$, $\quad I_q^0 = \frac{\sum q_1 p_0}{\sum q_0 p_0}$
> * **Paasche-indexek (1-es súlyozás):** $I_p^1 = \frac{\sum q_1 p_1}{\sum q_1 p_0}$, $\quad I_q^1 = \frac{\sum q_1 p_1}{\sum q_0 p_1}$
> * **Fisher-indexek:** $I_p^F = \sqrt{I_p^0 \cdot I_p^1}$, $\quad I_q^F = \sqrt{I_q^0 \cdot I_q^1}$
> * **Tényezőpróba:** $I_v = I_p^0 \cdot I_q^1 = I_p^1 \cdot I_q^0 = I_p^F \cdot I_q^F$

### Exceles megoldás és hiányos adatok kezelése
Készítsd el a rutin $2 \times 2$-es táblát ($q_0, q_1$ sorokban; $p_0, p_1$ oszlopokban), és töltsd ki, amit tudsz (`=SZORZATÖSSZEG(q; p)`).

> [!example] A konzultációs borszaküzlet-feladat trükkje
> Nem volt megadva a 2025-ös ár ($p_1$), viszont a szöveg megadta a 2025-ös teljes árbevételt ($\sum q_1 p_1 = 25,312$ millió Ft).
> * A $\sum q_0 p_1$ cella **üres marad**.
> * Így csak **Paasche-féle árindex** ($I_p^1 = \frac{\sum q_1 p_1}{\sum q_1 p_0}$) és **Laspeyres-féle volumenindex** ($I_q^0 = \frac{\sum q_1 p_0}{\sum q_0 p_0}$) számítható!
> * **Többletbevétel az árak megemeléséből (Ft-ban):** Ha forintot kérdez, **különbséget** számolj, ne hányadost: $\Delta_p = \sum q_1 p_1 - \sum q_1 p_0$.

> [!danger] Kritikus értelmezési buktató a volumenindexnél ($I_q$)!
> **TILOS** azt írni, hogy *„a volumen / az eladott darabszám 0,5%-kal nőtt”*!
> **Helyes megfogalmazás:** *„Az árbevétel 8%-kal nőtt, amelyből 7,5%-os növekedés az árak változásának, kb. 0,5%-os növekedés pedig a **volumenváltozás hatásának** köszönhető.”*
> **Miért?** Mert a volumenváltozásban a darabszám-változás ÉS az összetétel-változás együtt szerepel (pl. drágább borokból adtak el többet).

---

## 5. Feladat: Idősorok (11. hét)

**Honnan ismered fel?** Egy mutató (pl. napi árbevétel) időbeli alakulását kapod meg ($t = 1, 2, \dots, n$).

### 1. Vizuális ellenőrzés és Analitikus trendek
* **Mindig kezdd diagrammal!** Jelöld ki az adatokat $\Rightarrow$ Beszúrás $\Rightarrow$ XY pont/vonaldiagram. Ebből látod, van-e trend, törés vagy szezonalitás.
* **Lineáris trend:** `=TREND(y_tartomány)` (nem kell megadni az $x$-et, mert az Excel automatikusan $1, 2, 3, \dots$-nak veszi).
* **Exponenciális trend:** `=NÖV(y_tartomány)`
* **Illeszkedés jósága – Reziduális szórás ($s_e$):**
  $$s_e = \sqrt{\frac{\sum (y_t - \hat{y}_t)^2}{n}}$$
  * Excel képlet: `=GYÖK(SZUM((Tényleges_oszlop - Trend_oszlop)^2) / DARAB(Tényleges_oszlop))`
  * **Döntés:** Amelyiknél **kisebb** az $s_e$, az illeszkedik jobban!
  * **Értelmezés:** *„A tényleges napi árbevételek átlagosan 38,5 ezer Ft-tal térnek el a lineáris trendvonaltól.”*
* **Paraméterek kinyerése és értelmezése:**
  * Lineáris trendnél: `=LIN.ILL(y_tartomány)` $\Rightarrow$ az **első** szám a meredekség ($\hat{\beta}_1$), a **második** a tengelymetszet ($\hat{\beta}_0$).
  * **Értelmezés:** *„A lineáris trend szerint az árbevétel naponta **átlagosan** 2,7 ezer Ft-tal nő.”* (Az *„átlagosan”* szó kötelező! $\hat{\beta}_0$-t idősoroknál általában nem értelmezzük.)

### 2. Mozgóátlagolás és Trendválasztás
* **Tagszám ($m$) megválasztása:** Ha szezonalitás van, $m$ legyen a **periódus hossza** (pl. napi adatoknál heti szezonalitás $\Rightarrow m = 7$; havi adatoknál $m = 12$; negyedévesnél $m = 4$).
* **Páratlan mozgóátlag (pl. $m = 7$):** Az első 3 és az utolsó 3 sor üres marad! A 4. sorba írd be: `=ÁTLAG(B2:B8)` (3 előtte, ő maga, 3 utána), és húzd le.
* **Analitikus vs. Mozgóátlag választása:**
  * Ha látványos **törés / irányváltás** van az idősorban $\Rightarrow$ **Mozgóátlag** (mert leköveti a görbét).
  * Ha a kettő közel azonos $\Rightarrow$ **Analitikus trend** (mert alkalmas előrejelzésre, és paraméterei értelmezhetők).

### 3. Dekompozíció (Additív vs. Multiplikatív)
* **Additív modell** ($y_t = \hat{y}_t + s_j + \varepsilon_t$): A trendtől való kilengések **abszolút mértéke** állandó.
* **Multiplikatív modell** ($y_t = \hat{y}_t \cdot s_j^* \cdot v_t$): A trendtől való kilengések **aránya** állandó (magasabb trendértékeknél nagyobbak a kilengések).

#### Dekompozíció lépései Excelben (additív példa alapján)
1. **Trend leválasztása:**
   * Additív: `= Tényleges - Trend` (csak ahol van trendérték!).
   * Multiplikatív: `= Tényleges / Trend`.
2. **Szezonok azonosítása (pl. hét napjai):**
   * Használd a `=HÉT.NAPJA(dátum_cella; 2)` függvényt (a `2`-es paraméter miatt hétfő = 1, ..., vasárnap = 7), vagy írd be kézzel és másold le az `1, 2, 3, 4, 5, 6, 7` sorozatot.
3. **Szezonális eltérések / Szezonindexek kiszámítása:**
   * Készíts **Pivot táblát**: Sorokba a `Szezon (Nap)`, Értékekbe a `Leválasztás` **Átlaga**.
   * *(Ha a nyers szezonális eltérések átlaga nem 0 – vagy multiplikatívnál nem 1 –, akkor tisztítani kell: additívnál kivonod belőlük az átlagukat, multiplikatívnál elosztod őket az átlagukkal!)*
4. **Véletlen hatás ($\varepsilon_t$) egy adott napra:**
   * Additív: `= Tényleges - Trend - Szezonális_eltérés`.
   * Multiplikatív: `= Tényleges / (Trend * Szezonindex)`.
5. **Modell szerinti (előrejelzett) érték („Mekkorának kellett volna lennie?”):**
   * Véletlen hatás **nélkül**!
   * Additív: `= Trend + Szezonális_eltérés`.
   * Multiplikatív: `= Trend * Szezonindex`.

> [!example] Tökéletes szöveges értelmezés egy adott napra (szept. 24.)
> *„Szeptember 24-én a tényleges árbevétel **423 ezer Ft** volt. Pusztán a hosszú távú tendencia (trend) alapján **393 ezer Ft**-nak kellett volna lennie. Mivel ez egy csütörtöki nap, amikor jellemzően többen vásárolnak, a szezonhatás ezt átlagosan **34 ezer Ft-tal növelte** – így a modell szerint **426 ezer Ft**-ra számítottunk volna. Ehhez képest az adott napon egy **-3 ezer Ft-os véletlen hatás** (pl. rossz idő) érte a boltot, így alakult ki a tényleges 423 ezer Ft-os árbevétel.”*

---

## 📝 Vizsgaszerű Tesztkérdések

> [!faq]- Egy vegyes kapcsolatnál a külső szórás $\sigma_K = 0$. Mit jelent ez a részátlagokra és a kapcsolat szorosságára nézve?
> Azt jelenti, hogy minden részsokaság (csoport) részátlaga hajszálpontosan megegyezik a főátlaggal ($\overline{Y}_j = \overline{Y}$). Emiatt $H^2 = 0$ és $H = 0$, vagyis a két ismérv között **függetlenség** van.

> [!faq]- Az informatika és statisztika pontszám között $r = 0,82$ ($R^2 = 67\%$). A tanulmányi átlag kiszűrése után a parciális korreláció $r_{Y1.2} = 0,45$ ($r_{Y1.2}^2 = 20\%$). Hány százalékkal csökkenti az informatika pontszám ismerete a statisztika pontszámmal kapcsolatos bizonytalanságunkat?
> **67%-kal!** A bizonytalanságcsökkenést (PRE) mindig a kétváltozós $R^2$ mutatja meg, mert ebbe minden áttételes információ is beleszámít. A parciális korreláció csak a közvetlen kapcsolat szorosságát mutatja a harmadik változó kiszűrése után.

> [!faq]- Egy borszaküzletnél a Laspeyres-féle volumenindex $I_q^0 = 100,5\%$. Helyes-e az a megállapítás, hogy „az eladott borok darabszáma 0,5%-kal nőtt”?
> **Nem helyes!** A volumenindex nem a puszta darabszámváltozást ($I_{\sum q}$) méri, hanem a darabszám- és az összetétel-változás együttes hatását. Helyesen: *„Az árbevétel 0,5%-kal nőtt a volumenváltozás hatására.”*

> [!faq]- Standardizálásnál mi a különbség a különbségfelbontás ($K', K''$) és a hányadosfelbontás ($I', I''$) átlagolása között?
> A különbségfelbontásnál (Kitagawa-módszer) **számtani átlagot** (`=ÁTLAG(...)`), míg a hányadosfelbontásnál (indexeknél) **mértani közepet** (`=MÉRTANI.KÖZÉP(...)`) kell számolni, mert az indexek szorzatkapcsolatban állnak egymással ($I = I' \cdot I''$).

> [!faq]- Egy napi adatokat tartalmazó, heti szezonalitást mutató idősoron mozgóátlagolást végzünk. Mekkora tagszámot ($m$) válasszunk, és hány adatot veszítünk az idősor két végén?
> A heti szezonalitás miatt a periódus hossza 7 nap, ezért **$m = 7$ tagú (páratlan)** mozgóátlagot kell választani. Mivel páratlan a tagszám, az idősor elején 3, a végén 3, azaz összesen **$m - 1 = 6$ adatot** veszítünk.