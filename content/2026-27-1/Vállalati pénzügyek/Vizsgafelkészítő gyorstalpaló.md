---
title: Vizsgafelkészítő gyorstalpaló
course: Vállalati pénzügyek
tags:
  - vallalati-penzugyek
  - vizsgafelkeszito
  - penzugyek
  - capm
  - wacc
  - kotveny
  - reszveny
  - osztalekpolitika
---

> [!abstract] Összefoglaló
> Ez a jegyzet a **Vállalati pénzügyek** tárgy teljes, 1–12. heti elméleti és számolós vizsgaanyagát foglalja össze heti bontásban. Kifejezetten az éles vizsga buktatóira, a képletgyűjteményből hiányzó összefüggésekre és a nagyfeladatok biztos megoldási receptjeire fókuszál.

> [!danger] Vizsgaszabályok és stratégia
> - **Időtartam:** 100 perc
> - **Pontozás:** max. **70 pont** (30 pont teszt + 40 pont számolós kifejtős)
> - **Minimum feltételek:** Mindkét részből el kell érni az **50%-ot**. A tesztből legalább **8 helyes válasz** szükséges ahhoz, hogy a számolós részt egyáltalán kijavítsák!
> - **Stratégia:** Kezdj a teszttel, de ne ragadj le egy-egy számolós tesztkérdésen — előbb húzd be a biztos elméletieket, majd a nagyfeladatoknál minden részszámítást írj le, mert a részpontok rengeteget érnek!

---

## 1–2. hét: A pénz időértéke, járadékok és beruházási döntések

### Elméleti alapok

> [!definition] A pénz időértéke (Time Value of Money)
> Egy ma rendelkezésre álló forint többet ér, mint egy jövőben megkapott forint, mert a mai pénzt be lehet fektetni, így az a jövőig kamatot (hozamot) termel.

- **Jövőérték ($FV$):** Mennyire nő egy mai összeg a kamatos kamatozás (*compounding*) hatására:
  $$FV = C_0 \cdot (1 + r)^t$$
- **Jelenérték ($PV$):** Mennyit ér ma egy jövőbeli pénzáramlás a diszkontálás után:
  $$PV = \frac{C_t}{(1 + r)^t} = C_t \cdot DF(t; r)$$
  Ahol $DF(t; r) = \frac{1}{(1+r)^t}$ a **diszkontfaktor** (1 Ft jövőbeli pénz mai értéke).

> [!definition] Nettó jelenérték ($NPV$) és Belső megtérülési ráta ($IRR$)
> - **$NPV$ (Net Present Value):** A projekt jövőbeli pénzáramlásainak jelenértéke mínusz a kezdeti beruházási költség ($C_0$ negatív). **Döntési szabály:** Ha $NPV > 0$, a projekt értéket teremt, el kell fogadni.
> - **$IRR$ (Internal Rate of Return):** Az a diszkontráta, amely mellett a projekt $NPV$-je pontosan nulla ($NPV = 0$). **Döntési szabály:** Ha $IRR > r$ (tőkeköltség), a projekt elfogadható.

### Járadékképletek összehasonlítása

| Járadék típusa | Jellemzője | Képlet (jelenérték $t=0$-ban) |
| :--- | :--- | :--- |
| **Örökjáradék** (*Perpetuity*) | Végtelen ideig állandó $C$ kifizetés ($t=1$-től) | $$PV = \frac{C}{r}$$ |
| **Növekvő örökjáradék** | Végtelen ideig $g$ ütemben nő ($r > g$) | $$PV = \frac{C_1}{r - g}$$ |
| **Annuitás** (*Annuity*) | Véges ($t$ évig) állandó $C$ kifizetés | $$PV = C \cdot AF(t; r) = C \cdot \frac{1}{r}\left(1 - \frac{1}{(1+r)^t}\right)$$ |
| **Esedékes annuitás** | Az első kifizetés **ma ($t=0$)** történik | $$PV = C + C \cdot AF(t-1; r)$$ |

### Beruházási mutatók és $EAC$

| Mutató | Figyelembe veszi az időértéket? | Fő gyengesége / Mire jó? |
| :--- | :---: | :--- |
| **Egyszerű megtérülési idő ($PP$)** | Nem | Csak a tőkeigényt nézi; nem nézi a megtérülés utáni pénzáramokat és a kockázatot sem. |
| **Diszkontált megtérülési idő ($DPP$)** | Igen | A megtérülés *utáni* pénzáramokat továbbra is figyelmen kívül hagyja. |
| **$NPV$** | Igen | A legjobb döntési kritérium, additív (projektek összeadhatók). |
| **$IRR$** | Igen | Előjelváltásnál több $IRR$ is lehet; eltérő méretű projekteknél félrevezető. |
| **Költség/nyereség egyenértékes ($EAC$)** | Igen | **Eltérő élettartamú**, ismételhető gépek/projektek összehasonlítására: $$EAC = \frac{NPV}{AF(t; r)}$$ |

> [!danger] 1–2. heti vizsgabuktatók
> 1. **Halasztott örökjáradék csapda:** A $\frac{C_t}{r-g}$ képlet **mindig egy időszakkal az első kifizetés elé** ($t-1$-be) hozza az értéket! Ha az első kifizetés $t=4$-ben van, a képlet $t=3$-ra számol, ezért **3 évvel** kell visszadiszkontálni, nem 4-gyel!
> 2. **Annuitásfaktor kapcsolata:** $AF(t; r) = \sum_{i=1}^t DF(i; r)$ (a diszkontfaktorok összege, nem szorzata!).
> 3. **Fisher-egyenlet (Reálhozam):** Nincs a képletgyűjteményen!
>    $$r_{\text{reál}} = \frac{1 + r_{\text{nom}}}{1 + \pi} - 1$$

---

## 3. hét: Kötvények értékelése és hozamgörbe

### Elméleti alapok

> [!definition] Kötvény és Elemi (zéró-kupon) kötvény
> - **Kötvény:** Hitelviszonyt megtestesítő értékpapír, amelyben a kibocsátó vállalja a névérték (tőke) és az előre rögzített kamatok (kuponok) meghatározott időpontokban történő kifizetését.
> - **Elemi (zéró-kupon) kötvény:** Nem fizet időközi kamatot, csak lejáratkor a névértékét (pl. 1 Ft-ot). Árfolyama megegyezik a diszkontfaktorral: $P_t = DF_t = \frac{1}{(1+r_t)^t}$.

> [!done] 💡 Érthető magyarázat
> A kötvény árfolyama és a piaci kamatláb **fordítottan arányos** (libikóka-hatás): ha a piaci kamatok emelkednek, a régi, alacsonyabb kamatú kötvényed kevésbé vonzó, így az ára **esik**.

### Számolós nagyfeladat gyorstalpaló

1. **Pénzáramlás felírása típusonként:**
   - *Lejáratkor egy összegben törlesztő:* minden időszakban csak kamat, a végén kamat + teljes névérték.
   - *Egyenletes tőketörlesztésű:* minden időszakban a tőketörlesztés $\frac{\text{Névérték}}{n}$, a kamatot pedig **mindig az aktuálisan még fennálló tőketartozásra** számoljuk!
2. **Hozamgörbe számítása elemi kötvényekből:**
   $$P_t = \frac{1}{(1 + r_t)^t} \implies r_t = \left(\frac{1}{P_t}\right)^{\frac{1}{t}} - 1$$
3. **Bruttó és nettó árfolyam:**
   $$P_{\text{bruttó}} = P_{\text{nettó}} + \text{Felhalmozott (törtidőszakos) kamat}$$
   A tőzsdén jellemzően a **nettó árat** jegyzik, de a vevő a **bruttó árat** fizeti ki.

> [!danger] 3. heti vizsgabuktatók
> - **„Ma lesz kamatfizetés”:** Ha a feladat szerint pont ma van kamatfizetés, és a kötvény árfolyamát kérdezik, a **mai kifizetés még benne van a bruttó árban** (diszkontálás nélkül hozzá kell adni!), a jövőbeli kifizetéseket pedig a *hátralévő* idővel kell diszkontálni.
> - **Féléves kamatfizetés:** Egy $10\%$ névleges kamatú kötvény félévente **5%-ot** fizet! A hozamgörbénél a kitevők $0{,}5; 1; 1{,}5; 2$.
> - **Realizált hozam:** A képlet végén **ne felejtsd el levonni az 1-et** ($\left(\frac{FV}{P_0}\right)^{1/t} - 1$)!
> - **Tesztcsapda:** Az elemi kötvény *pénzáramlásának* meghatározásához csak a **névérték és a futamidő** kell (az elvárt hozam csak az árazáshoz kell!).

---

## 4. hét: Részvények értékelése

### Elméleti alapok

> [!definition] Osztalékdiszkontálási modell (DDM / Gordon-modell)
> Egy részvény reális piaci árfolyama a jövőben várható összes osztalékának jelenértéke. Állandó $g$ növekedési ütem mellett ($r > g$):
> $$P_0 = \frac{DIV_1}{r - g}$$

- **Fenntartható növekedési ütem:** $g = ROE \cdot (1 - dp)$, ahol $dp = \frac{DIV_1}{EPS_1}$ az osztalékfizetési hányad, $(1 - dp)$ pedig a visszaforgatási hányad (*plowback ratio*).
- **Elvárt hozam felbontása:**
  $$r = \underbrace{\frac{DIV_1}{P_0}}_{\text{Osztalékhozam } (DY)} + \underbrace{g}_{\text{Árfolyamnyereség}}$$

> [!definition] Növekedési lehetőségek jelenértéke ($PVGO$)
> A részvényárfolyam azon része, amely a jövőbeli pozitív $NPV$-jű beruházásokból (visszaforgatásból) származik:
> $$P_0 = \frac{EPS_1}{r} + PVGO \implies PVGO = P_0 - \frac{EPS_1}{r}$$

> [!done] 💡 Érthető magyarázat
> Képzeld el a céget „fejőstehénként” (*cash cow*), amely semmit nem forgat vissza, minden nyereségét ($EPS_1$) kiosztja örökjáradékként: ekkor az értéke $\frac{EPS_1}{r}$. Ha ennél többet ér a részvény ($PVGO > 0$), az azért van, mert a cég a visszaforgatott pénzből **magasabb hozamot ($ROE$) ér el, mint amit a befektetők elvárnak ($r$)**.

### Számolós nagyfeladat gyorstalpaló (Kétfázisú növekedés)

Ha a cég pl. 5 évig más osztalékpolitikát folytat, majd a 6. évtől beáll állandó növekedésre:
1. Készíts egy táblázatot ($t = 1, 2, 3, 4, 5, 6$): számold ki minden évre a $dp$, $g$, $EPS_t$ és $DIV_t$ értékeket!
2. Az $1$–$5$. év osztalékait egyenként diszkontáld $t=0$-ba!
3. A $6$. évtől induló állandó növekedésű osztalékok értékét számold ki a Gordon-modellel $t=5$-re: $P_5 = \frac{DIV_6}{r - g_6}$, majd ezt is diszkontáld vissza 5 évvel: $\frac{P_5}{(1+r)^5}$!
4. Add össze a jelenértékeket!

> [!tip] $PVGO$ döntési szabály (kedvenc vizsgakérdés!)
> - Ha **$ROE > r$** $\implies PVGO > 0$: a visszaforgatás értéket teremt $\rightarrow$ **csökkenteni kell az osztalékfizetési rátát** (többet visszaforgatni).
> - Ha **$ROE < r$** $\implies PVGO < 0$: a cég pénzt éget a beruházásokkal $\rightarrow$ **ki kell fizetni 100%-ot osztalékként**.

> [!warning] Piaci érték vs. Könyv szerinti érték
> A **saját tőke piaci értéke (kapitalizáció)** mindig $E = n \cdot P_0$. Eltérhet a könyv szerinti értéktől ($n \cdot \text{könyv szerinti érték}$), mert a piaci ár a *jövőbeli* pénzáramlások várakozásait tükrözi, a könyv szerinti pedig múltbeli számviteli adat.

---

## 5. hét: Derivatívák (Határidős ügyletek és Opciók)

### Forward vs. Futures

| Tulajdonság | Forward | Futures |
| :--- | :--- | :--- |
| **Piac típusa** | Tőzsdén kívüli (OTC) | Tőzsdei |
| **Szabványosítás** | Egyedi feltételek (összeg, lejárat) | Teljesen szabványosított |
| **Elszámolás** | Csak lejáratkor | Napi elszámolás (*mark-to-market*) |
| **Partnerkockázat** | Van (nemteljesítési kockázat) | Gyakorlatilag nincs (elszámolóház garantálja) |

### Opciók (Call és Put)

> [!definition] Opció
> Olyan származtatott ügylet, amelyben a **vevő (Long)** *jogot* szerez (kötelezettség nélkül) egy eszköz előre rögzített áron ($K$, kötési ár) történő megvételére (**Call**) vagy eladására (**Put**), amiért **opciós díjat (prémiumot)** fizet az **eladónak / kiírónak (Short)**.

| Pozíció | Jog vagy kötelezettség? | Mikor nyer? | Max. nyereség / veszteség |
| :--- | :--- | :--- | :--- |
| **Long Call** (Vételi jog) | Jog (vételre) | Ha az árfolyam **emelkedik** ($S_T > K$) | Végtelen / opciós díj |
| **Short Call** | Kötelezettség (eladásra) | Ha az árfolyam stagnál vagy esik | Opciós díj / végtelen |
| **Long Put** (Eladási jog) | Jog (eladásra) | Ha az árfolyam **esik** ($S_T < K$) | $K - \text{díj}$ / opciós díj |
| **Short Put** | Kötelezettség (vételre) | Ha az árfolyam stagnál vagy nő | Opciós díj / $K - \text{díj}$ |

> [!danger] Fejből tudandó árazási képletek (nincsenek a képletgyűjteményen!)
> - **Részvény forward ára** ($y$ = osztalékhozam):
>   $$F = S_0 \cdot (1 + r_f - y)^t$$
> - **Deviza kamatparitás** (pl. EUR/HUF árfolyamnál a számlálóban a HUF kamat van!):
>   $$F_{\text{EUR/HUF}} = S_{\text{EUR/HUF}} \cdot \frac{1 + r_{\text{HUF}}}{1 + r_{\text{EUR}}}$$

---

## 6. hét: Cash Flow és Projektértékelés

### A projekt Cash Flow levezetése

Egy beruházás megítéléséhez a **szabad pénzáramlásra ($FCF$)** van szükség, nem a számviteli nyereségre!

1. $\text{Árbevétel} - \text{Működési költségek} = EBITDA$
2. $EBITDA - \text{Amortizáció } (DA) = EBIT$ (üzemi eredmény)
3. $EBIT - \text{Adó } (EBIT \cdot T_c) = NOPLAT$ (adózott üzemi eredmény)
4. **Működési Cash Flow:** $OCF = NOPLAT + DA$ *(az amortizációt visszaadjuk, mert nem valódi pénzkiáramlás, csak az adót csökkentette!)*
5. **Projekt szabad Cash Flow ($FCF$):**
   $$FCF = OCF - CAPEX - \Delta NWC$$

> [!done] 💡 Érthető magyarázat: A nettó forgótőke ($\Delta NWC$)
> A nettó forgótőke ($NWC = \text{Készletek} + \text{Vevők} - \text{Szállítók}$) a napi működésben „benne ragadt” pénz. Ha a készletek $1\text{ mFt}$-tal **nőnek** ($\Delta NWC = +1$), akkor ahhoz pénzt kellett kivenni a kasszából, tehát a Cash Flow **csökken** $1\text{ mFt}$-tal! A projekt végén a felszabaduló forgótőke pozitív Cash Flow-ként visszajön.

> [!danger] 6. heti vizsgabuktatók
> - **Elsüllyedt költség (*sunk cost*):** A múltban már elköltött pénzt (pl. korábbi K+F költség, piackutatás) **SOHA nem szabad** belevenni a projekt Cash Flow-jába!
> - **Alternatív költség:** Ha egy meglévő, kihasználatlan épületet használunk a projekthez, amelyet különben el lehetne adni vagy bérbe lehetne adni, annak elmaradt bevételét **bele kell számolni** költségként!
> - **Finanszírozási hatások (kamat):** A projekt Cash Flow-jából **kihagyjuk a hitelkamatokat** (mert a finanszírozás költségét a diszkontráta, azaz a $WACC$ már tartalmazza).
> - **Negatív $EBIT$ adózása:** Mindig olvasd el a feladat szövegét! Ha azt írja, hogy *„negatív eredménynél nem fizet adót, nincs visszatérítés”*, akkor az adott évben az adó $= 0$.

---

## 8. hét: Portfólióelmélet

### Elméleti alapok

Minden befektetést két szám ír le: **várható hozam ($E(r)$)** és **kockázat (szórás, $\sigma$)**.

- **Portfólió várható hozama:** Sima súlyozott átlag:
  $$E(r_p) = w_1 E(r_1) + w_2 E(r_2)$$
- **Kéteszközös portfólió varianciája:**
  $$\sigma_p^2 = w_1^2 \sigma_1^2 + w_2^2 \sigma_2^2 + 2 w_1 w_2 \sigma_1 \sigma_2 \rho_{1,2}$$
  *(Mivel $COV_{1,2} = \sigma_1 \sigma_2 \rho_{1,2}$, mátrixos feladatnál az utolsó tag egyszerűen $2 w_1 w_2 COV_{1,2}$.)*

> [!definition] Diverzifikáció és a kétféle kockázat
> - **Egyedi (specifikus) kockázat:** Csak az adott vállalatot érinti (pl. gyártűz, rossz menedzsment). **Diverzifikációval eltüntethető.**
> - **Piaci (szisztematikus) kockázat:** Az egész gazdaságot érinti (pl. válság, infláció). **Nem tüntethető el** diverzifikációval.

> [!done] 💡 Érthető magyarázat: A korreláció ($\rho$) hatása
> - $\rho = +1$: A két részvény teljesen egyszerre mozog $\rightarrow$ **nincs diverzifikáció** (a portfólió szórása lineárisan, egyenes mentén változik).
> - $\rho < +1$: A görbe **balra behajlik**, vagyis csökken a kockázat.
> - $\rho = -1$: Tökéletes ellentétes mozgás $\rightarrow$ megfelelő súlyozással **teljesen kockázatmentes ($\sigma_p = 0$) portfólió** állítható elő!

### Hatékony portfóliók, $CML$ és Sharpe-ráta

- **Hatékony határ (*Efficient Frontier*):** A minimum varianciájú portfóliótól **felfelé** futó görbe — adott kockázat mellett ezek adják a legmagasabb hozamot.
- **Érintési portfólió ($T$) és Tőkepiaci egyenes ($CML$):** Ha van kockázatmentes eszköz ($r_f$), abból érintőt húzunk a hatékony határhoz. Az érintési pont ($T$) a legjobb kockázatos portfólió, amelynek a **legnagyobb a Sharpe-rátája**.
- **Szeparációs tulajdonság:** Minden racionális befektető ugyanazt a $T$ portfóliót választja, majd a saját kockázatvállalása szerint keveri $r_f$-fel (**Lending**: betét elhelyezése $r_f$ és $T$ között; **Borrowing**: hitelfelvétel $T$-n túl).

> [!danger] Fejből tudandó képletek a 8. hétről!
> - **Sharpe-ráta** *(nincs a képletgyűjteményen!)*:
>   $$\text{Sharpe-ráta} = \frac{E(r_p) - r_f}{\sigma_p}$$
> - **Kockázatmentes ($r_f$) + kockázatos ($M$) portfólió szórása:** Mivel $\sigma_f = 0$, a képlet leegyszerűsödik:
>   $$\sigma_p = w_M \cdot \sigma_M \implies w_M = \frac{\sigma_p}{\sigma_M}, \quad w_f = 1 - w_M$$

---

## 9. hét: CAPM (Tőkepiaci árfolyamok modellje)

### Elméleti alapok

> [!definition] Béta ($\beta$) és CAPM
> - **Béta ($\beta$):** Egy eszköz piaci (szisztematikus) kockázatát méri — megmutatja, hogy a piac $1\%$-pontos elmozdulására várhatóan hány százalékponttal reagál a részvény.
>   $$\beta_i = \frac{COV_{i,M}}{\sigma_M^2} = \rho_{i,M} \cdot \frac{\sigma_i}{\sigma_M}, \qquad \beta_p = w_1 \beta_1 + w_2 \beta_2$$
> - **CAPM képlet:**
>   $$E(r_i) = r_f + \beta_i \cdot \underbrace{(E(r_M) - r_f)}_{MRP}$$

**Fix értékek (tesztkedvencek):** $\beta_M = 1$ (piaci portfólió), $\beta_f = 0$ (kockázatmentes eszköz). Negatív bétájú eszköz hozama lehet pozitív is (csak kisebb, mint $r_f$)!

### $CML$ vs. $SML$ összehasonlítás

| Szempont | $CML$ (Tőkepiaci egyenes) | $SML$ (Értékpapír-piaci egyenes) |
| :--- | :--- | :--- |
| **Vízszintes tengely** | Teljes kockázat (szórás, $\sigma$) | Piaci kockázat (béta, $\beta$) |
| **Mire érvényes?** | Csak hatékony portfóliókra | Minden részvényre és portfólióra |
| **Meredeksége** | Sharpe-ráta: $\frac{E(r_M) - r_f}{\sigma_M}$ | Piaci kockázati prémium: $E(r_M) - r_f$ |

> [!tip] Alul- vagy túlértékelt? ($SML$ szabály)
> - **Az $SML$ FÖLÖTT van** (ténylegesen várt hozam $>$ CAPM elvárt hozam) $\implies$ **ALULÁRAZOTT (olcsó)** $\rightarrow$ **VÉTEL!**
> - **Az $SML$ ALATT van** (ténylegesen várt hozam $<$ CAPM elvárt hozam) $\implies$ **TÚLÁRAZOTT (drága)** $\rightarrow$ **ELADÁS!**

### Számolós nagyfeladat gyorstalpaló: „Hatékony / jól diverzifikált-e?”

Bármely portfólió teljes varianciája: $\sigma_p^2 = \beta_p^2 \cdot \sigma_M^2 + \sigma_{\varepsilon}^2$.
1. Számold ki a portfólió teljes varianciáját ($\sigma_p^2$).
2. Számold ki a portfólió bétáját ($\beta_p$), majd a **piaci varianciát**: $\beta_p^2 \cdot \sigma_M^2$.
3. Vesd össze a kettőt:
   - Ha $\sigma_p^2 = \beta_p^2 \cdot \sigma_M^2 \implies \sigma_{\varepsilon}^2 = 0$ $\rightarrow$ **Jól diverzifikált / hatékony!**
   - Ha $\sigma_p^2 > \beta_p^2 \cdot \sigma_M^2 \implies$ maradt benne egyedi kockázat $\rightarrow$ **Nem hatékony!**

> [!danger] 9. heti vizsgabuktatók
> - **Variancia-kovariancia mátrix:** A főátlóban eleve **varianciák ($\sigma^2$)** vannak — NE emeld őket újra négyzetre! Viszont a portfólió szórásához a végén **ne felejts el gyököt vonni**!
> - **Szóhasználat:** A $\sigma_p$ a portfólió **teljes kockázata**, NEM a piaci kockázata!
> - **$E(r_M)$ vs. $MRP$:** Ha a feladat a *piaci kockázati prémiumot ($MRP$)* adja meg, akkor abból **már ne vond ki** még egyszer az $r_f$-et!

---

## 10. hét: Hatékony piacok és Osztalékpolitika

### I. Hatékony piacok hipotézise (EMH)

> [!definition] Fama vs. Jensen definíciója
> - **Eugene Fama:** A piac hatékony, ha az árak minden rendelkezésre álló információt pontosan tükröznek.
> - **Michael Jensen:** A piac addig hatékony, amíg az adott információhalmaz alapján — a **tranzakciós költségekkel és kockázattal korrigálva** — nem lehet tartósan többlethozamot elérni.

| Hatékonysági forma | Mit tükröznek az árak? | Melyik elemzés NEM működik? |
| :--- | :--- | :--- |
| **Gyenge** | Minden múltbeli árfolyam-információt (*random walk*) | Technikai elemzés |
| **Közepes (fél-erős)** | Minden nyilvánosan elérhető információt | Technikai + Fundamentális elemzés |
| **Erős** | Minden információt (a bennfentes/magáninfót is) | Semmi (még a bennfentesek sem nyernek) |

### II. Osztalékpolitika

- **A 4 dátum időrendben:** Bejelentés napja (*declaration*) $\rightarrow$ **Ex-dividend nap** (ekkor esik az árfolyam $DIV$-vel!) $\rightarrow$ Nyilvántartás napja (*record*) $\rightarrow$ Kifizetés napja (*payment*).
- **Jelzésérték (*signaling*):** A befektetőket a vezetők osztalék-*változtatása* érdekli (a cégek kisimítják az osztalékot, nem reziduális politikát követnek).

> [!definition] Modigliani–Miller (MM) osztalékpolitikai irrelevancia
> Tökéletes tőkepiacon (adók, tranzakciós költségek és információtartalom nélkül) az osztalékpolitika **nem befolyásolja** sem a vállalat értékét, sem a részvényesek vagyonát.

### Számolós nagyfeladat gyorstalpaló (5 alaplogika)

1. **Bejelentés napja:** Információtartalom nélkül $P$ és $E$ **változatlan**. (Ha pozitív $NPV$-jű projektet jelentenek be, $P$ azonnal nő $\frac{NPV}{n}$-nel.)
2. **Készpénzosztalék:** $P_{\text{ex}} = P_0 - DIV$, a kapitalizáció csökken $\sum DIV$-vel, a darabszám és az alaptőke változatlan.
3. **Részvény-visszavásárlás:** Tökéletes piacon **az árfolyam ($P$) VÁLTOZATLAN marad!** Csak a darabszám csökken: $\Delta n = \frac{\text{Összeg}}{P}$.
4. **Új részvény kibocsátása (tőkeemelés):** Ha az új papírokra **nem jár** a mostani osztalék, akkor a kibocsátási ár **$P_{\text{ex}} = P_0 - DIV$**, és a kibocsátandó darabszám $\Delta n = \frac{\text{Tőkeigény}}{P_{\text{ex}}}$.
5. **Osztalékrészvény vs. Részvényaprózás:**

| Szempont | Osztalékrészvény (*Stock dividend*) | Részvényaprózás (*Stock split*) |
| :--- | :--- | :--- |
| **Piaci érték ($E$) és tulajdoni arány** | Változatlan | Változatlan |
| **Darabszám ($n$) / Árfolyam ($P$)** | Nő / Arányosan csökken | Nő / Arányosan csökken |
| **Névérték** | **Változatlan** | **Arányosan csökken** |
| **Alaptőke (jegyzett tőke)** | **Nő** | **Változatlan** |

---

## 11. hét: Tőkeszerkezet ($WACC$, MM I–II.)

### Elméleti alapok

A mérleg két oldala mindig egyensúlyban van: $V = A = D + E$.
- **Vállalati tőkeköltség ($r_A$, adó nélküli $WACC$):**
  $$r_A = \frac{D}{V} \cdot r_D + \frac{E}{V} \cdot r_E$$
- **Eszköz béta ($\beta_A$):**
  $$\beta_A = \frac{D}{V} \cdot \beta_D + \frac{E}{V} \cdot \beta_E$$

> [!definition] Modigliani–Miller I. és II. tétele (adó nélkül)
> - **MM I. (Torta-elv):** Tökéletes piacon (adó és csődköltség nélkül) a tőkeszerkezet nem befolyásolja a cég értékét. **4 dolog garantáltan VÁLTOZATLAN marad:** $V$, $P$, $r_A$ és $\beta_A$.
> - **MM II.:** A tőkeáttétel ($\frac{D}{E}$) növelésével a saját tőke kockázatosabb lesz, ezért $r_E$ és $\beta_E$ lineárisan nő:
>   $$r_E = r_A + (r_A - r_D)\frac{D}{E}, \qquad \beta_E = \beta_A + (\beta_A - \beta_D)\frac{D}{E}$$

- **Társasági adóval ($T_c$) — Adózott $WACC$:** A hitel kamata adóalap-csökkentő (kamat adópajzs), ezért a hitel olcsóbb lesz, és a $WACC$ csökken:
  $$WACC = (1 - T_c) \cdot r_D \cdot \frac{D}{V} + r_E \cdot \frac{E}{V}$$

> [!done] 💡 Érthető magyarázat: A „dráguló hitel” és az „$EPS$-csapda”
> - **Dráguló hitel:** Ha nagy hitelfelvételnél $r_D$ és $r_E$ is emelkedik, $r_A$ **mégis állandó marad**, mert az olcsóbb forrás (a hitel) nagyobb súlyt kap a portfólióban, és ez pontosan kiegyenlíti a kamatemelkedést.
> - **$EPS$-csapda:** Hitelfelvételnél az $EPS$ nő, de a részvényesek **nem járnak jobban**, mert a kockázat ($r_E$) pontosan akkora arányban nő, így az árfolyam ($P$) nem változik, a $P/E$ ráta pedig csökken.

> [!tip] A 10 másodperces vizsgatrükk (adó nélküli örökjáradéknál!)
> Ha a cég minden nyereségét kifizeti osztalékként ($P = \frac{EPS}{r_E}$) és nincs adó:
> 1. **Új $P/E$ ráta:** $P/E = \frac{1}{r_E'}$
> 2. **$EPS$ százalékos növekedése:** Pontosan megegyezik $r_E$ százalékos növekedésével: $\frac{r_E'}{r_E} - 1$!

> [!danger] 11. heti vizsgabuktatók
> - **„A hitelek kockázatmentesek”:** Ilyenkor $\beta_D = 0$ és $r_D = r_f$! Ne számolj rá semmi bonyolultat!
> - **Holding / több iparág:** Előbb súlyozott átlagold össze az egyes iparágak $r_A$-ját / $\beta_A$-ját, hogy megkapd a holding közös $r_A$-ját, majd abból számold ki a holding $r_E$-jét és $\beta_E$-jét!

---

## 12. hét: Finanszírozás a gyakorlatban

### 1. Finanszírozási források és eszközök
- **Belső vs. külső forrás:** A vállalatok a gyakorlatban beruházásaik **túlnyomó többségét belső forrásból** (visszaforgatott nyereség, amortizáció) fedezik.
- **Törzsrészvény:** Tulajdonjog, szavazati jog, korlátolt felelősség. Léteznek eltérő szavazati jogú részvényosztályok (*dual-class shares*).
- **Idegen tőke (hitel/kötvény):** Fix fizetési kötelezettség, csőd esetén elsőbbség, **kamat adóelőny**.
- **Hibrid eszközök:**
  - **Elsőbbségi részvény (*preferred stock*):** Jogi szempontból saját tőke (**az osztaléka NEM adóalap-csökkentő**), de fix osztaléka miatt a kötvényre hasonlít, és a törzsrészvényesek előtt kap osztalékot.
  - **Átváltható kötvény (*convertible bond*):** Előre rögzített arányban részvényre váltható kötvény.

### 2. Pénzügyi közvetítők összehasonlítása

| Közvetítő | Fő jellemzője |
| :--- | :--- |
| **Nyíltvégű befektetési alap** (*Mutual fund*) | Közös portfóliót menedzsel, bármikor bocsát ki és vált vissza jegyeket. |
| **Zártvégű alap** (*Closed-end fund*) | Induláskor **fix darabszámú** jegyet bocsát ki, ezekkel a tőzsdén kereskednek, az alap maga nem váltja vissza őket. |
| **ETF** (*Exchange-Traded Fund*) | Tőzsdén kereskedett, átlátható, likvid és **alacsony költségű** alap. |
| **Hedge fund** | Alternatív stratégiák, **magas kockázat és magas díjak**. |
| **Pénzpiaci alap** (*Money market fund*) | Rövid lejáratú, alacsony kockázatú, likvid eszközök. |

### 3. Kockázati tőke (VC) és IPO

- **Kockázati tőke (Venture Capital – VC):** Fiatal, nagy kockázatú és nagy növekedési potenciálú startupok finanszírozása **több lépcsőben (mérföldkövekhez kötve)**, tulajdonrészért cserébe, a végén **exittel** (IPO vagy eladás).

> [!definition] Az IPO (Elsődleges nyilvános részvénykibocsátás) 4 kulcsfogalma
> - **Underwriter (jegyzési garanciavállaló):** A befektetési bank, amely megvásárolja a részvényeket a cégtől és továbbértékesíti a nyilvánosságnak.
> - **Spread:** A nyilvános ajánlati ár és az *underwriter* által a cégnek fizetett ár különbsége (a bank díja).
> - **Prospectus (tájékoztató):** A kibocsátásról szóló hivatalos, részletes dokumentum.
> - **Underpricing (alulárazás):** A részvények valódi értékük alatti kibocsátása — ez a **kibocsátó vállalat (régi tulajdonosok) számára jelent rejtett költséget**.