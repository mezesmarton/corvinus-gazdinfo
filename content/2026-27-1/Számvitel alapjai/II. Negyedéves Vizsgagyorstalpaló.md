---
title: II. Negyedéves Vizsgagyorstalpaló
course: Számvitel alapjai
tags:
  - szamvitel
  - corvinus
  - vizsgafelkeszules
  - gyorstalpalo
---

# Számvitel Alapjai – II. Negyedéves Gyorstalpaló (7–12. hét)

> [!abstract] Összefoglaló
> Ez a jegyzet a Számvitel alapjai tárgy második negyedéves (7–12. heti) tananyagát foglalja össze vizsgafókuszúan: a finanszírozástól és az időbeli elhatárolásoktól kezdve a készletek, követelések, tárgyi eszközök és céltartalékok értékelésén át egészen a devizás tételekig, az összköltséges eredménykimutatásig és a direkt Cash Flow-ig. A cél, hogy 8–10 perc alatt átlásd a teljes rendszert, és kiszűrd a legtipikusabb vizsgacsapdákat.

---

## 1. Finanszírozás: Saját tőke és Hitelek (7. hét)

### Saját tőke műveletek
* **Tőkeemelés ázsióval:** Ha a tulajdonosok a névértéknél drágábban jegyeznek részvényt, a **névérték** a *Jegyzett tőke (F)*, a névérték feletti rész (**ázsió**) pedig a *Tőketartalék (F)* Követel oldalára kerül.
* **Tőkeleszállítás (tag kilépése):** A kilépő tulajdonos nem csak a jegyzett tőke rá eső részét viszi el! A saját tőke **minden elemét arányosan** (a tulajdoni hányad alapján) csökkenteni kell (Jegyzett tőke, Tőketartalék, Eredménytartalék).
* **Osztalék:** Csak a közgyűlés által **ténylegesen jóváhagyott** osztalékot könyveljük (`T Eredménytartalék – K Tartozás tulajdonosoknak / Bank`). A pusztán *javasolt* osztalék nem könyvelendő!

> [!example] Kilépő tag számítása
> Ha a Jegyzett tőke `80 000 eFt`, az Eredménytartalék `16 000 eFt`, és egy `10 000 eFt` jegyzett tőkével rendelkező tag kilép, akkor a tulajdoni aránya $\frac{10000}{80000} = 12,5\%$. Így az Eredménytartalékból is $16000 \times 0,125 = 2000\text{ eFt}$ illeti meg. Összesen `12 000 eFt`-ot kap.

### Hitelek év végi kezelése
* **Átsorolás:** December 31-én a hosszú lejáratú hitelből a **következő üzleti évben esedékes törlesztőrészletet** át kell sorolni rövid lejáratúvá: `T Hosszú lejáratú hitel (F) – K Rövid lejáratú hitel (F)`.
* **Kamat:** A tárgyévre jutó, de csak jövőre fizetendő kamatot el kell határolni (PIE).

---

## 2. Időbeli elhatárolások: AIE és PIE (8. hét)

Az időbeli elhatárolások az **összemérés elvét** szolgálják: minden bevételnek és költségnek abban az évben kell az eredményben megjelennie, amelyikhez gazdaságilag tartozik – függetlenül a pénzmozgástól vagy a számla dátumától.

> [!done] 💡 Érthető magyarázat
> Gondolj az **AIE**-re úgy, mint egy „jó hírre” a tárgyévi eredmény szempontjából (képzéskor **javítja** az eredményt, eszköz jellegű). A **PIE** pedig a „rossz hír” (képzéskor **rontja** az eredményt, kötelezettség jellegű).

| Mi történt? | Mi a baj az idei eredménnyel? | Típus | Képzés (tárgyév végén) | Feloldás (következő évben) |
| :--- | :--- | :---: | :--- | :--- |
| **Előre kifizetett/számlázott** jövő évi költség *(pl. biztosítás, bérleti díj)* | Túl sok a költség idén $\rightarrow$ kivesszük (**eredmény javul**) | **AIE** | `T AIE – K Költség` | `T Költség – K AIE` |
| **Még nem számlázott** idei bevétel *(pl. járó bankbetét kamat)* | Hiányzik egy bevétel $\rightarrow$ betesszük (**eredmény javul**) | **AIE** | `T AIE – K Bevétel` | `T Bevétel – K AIE` |
| **Még nem számlázott** idei költség *(pl. dec. rezsi, utólagos hitelkamat)* | Hiányzik egy költség $\rightarrow$ betesszük (**eredmény romlik**) | **PIE** | `T Költség/Ráf. – K PIE` | `T PIE – K Költség/Ráf.` |
| **Előre kiszámlázott/kapott** jövő évi bevétel *(pl. előfizetési díj)* | Túl sok a bevétel idén $\rightarrow$ kivesszük (**eredmény romlik**) | **PIE** | `T Bevétel – K PIE` | `T PIE – K Bevétel` |

> [!danger] Két klasszikus AIE/PIE vizsgacsapda
> 1. **ÁFA tilalom:** Soha ne számolj ÁFÁ-t az időbeli elhatárolásra! Mindig a **nettó** összegből határolunk el.
> 2. **Nyitó egyenlegek feloldása:** Ha a feladat elején a főkönyvi kivonatban látsz nyitó AIE-t vagy PIE-t, ellenőrizd a szövegben, hogy év közben feloldották-e már. Ha nem, az első dolgod, hogy kinullázd az ellentétes oldalon!

---

## 3. Készletek és Vevőkövetelések (9. hét)

### Készletek értékelése (NRÉ)
A készletek mérlegértéke a **bekerülési érték (KSZÉ)** és a **nettó realizálható érték (NRÉ)** közül a **kisebb**. Ha $\text{NRE} < \text{KSZE}$, akkor a különbözetet le kell írni (`T Készletek leírása / Közvetlen ráf. – K Készletek`).

$$\text{NRE} = \text{Varhato eladasi ar} - \text{Ertekesitessel kapcsolatosan meg felmerulo koltsegek}$$

> [!warning] Mi vonható le az NRÉ-nél és mi NEM?
> * **Le kell vonni:** ügynöki/közvetítői jutalék, kiszállítási és csomagolási költség, közvetlen értékesítési/marketingköltség.
> * **NEM szabad levonni:** az **adminisztratív ráfordításokat**! (Gyakori vizsgacsapda, hagyd figyelmen kívül.)

### Vevőkövetelések: Kétes vs. Behajthatatlan
* **Behajthatatlan követelés:** A vevő felszámolása lezárult, biztosan nem kapjuk meg a pénzt. **Közvetlenül a Vevők számlát csökkentjük:** `T Közvetlen ráf. – K Vevők`.
* **Kétes követelés (Értékvesztés):** Bizonytalan a befolyás (pl. 30 napon túli késedelem, folyamatban lévő felszámolás). Nem a Vevők számlát csökkentjük, hanem az eszköz-helyesbítő (kontraaktív) **Vevők értékvesztése (E)** számla Követel oldalát növeljük: `T Közvetlen ráf. – K Vevők értékvesztése`.

> [!danger] Korosításnál mindig az állományváltozást könyveld!
> Ha a korosító táblázat szerint év végére összesen `6 000 eFt` értékvesztés kell, de a *Vevők értékvesztése* számlán már van `4 000 eFt` nyitó egyenleg, akkor **csak a különbözetet (`2 000 eFt`)** szabad elkönyvelni!

---

## 4. Tárgyi eszközök és Immateriális javak (10. hét)

> [!definition] Tárgyi eszköz
> Olyan fizikai megjelenési formával rendelkező, tartós használatú eszköz, amelyet a vállalkozás a termelésben, szolgáltatásnyújtásban vagy adminisztrációban **egy évnél hosszabb ideig** használ, és amelynek elhasználódása jellemzően nem jár folyamatos pénzkiáramlással. (Nem monetáris eszköz.)

> [!definition] Immateriális eszköz
> Olyan **fizikai megjelenési formával nem rendelkező**, azonosítható, nem monetáris eszköz, amely tartósan (egy éven túl) szolgálja a vállalkozás tevékenységét (pl. szoftverlicenc, vásárolt bérleti jog, szabadalom).

### Bekerülési érték (Mi aktiválható?)
* **Része:** vételár, szállítási költség, alapozás, üzembe helyezés, cél szerinti átalakítás, kötelező hatósági tesztelés.
* **NEM része (azonnal eredmény/ráfordítás):** dolgozók betanítása, PR-célú átfestés, általános igazgatási költségek. *(A külön megvásárolt szoftver pedig külön, Immateriális eszközként jelenik meg.)*

### Értékcsökkenési (ÉCS) módszerek
* **Lineáris:** $\text{Eves ECS} = \frac{\text{Brutto ertek} - \text{Maradvanyertek}}{\text{Hasznos elettartam}}$
* **Teljesítményarányos:** $\text{ECS} = \frac{\text{Brutto ertek} - \text{Maradvanyertek}}{\text{Varhato osszteljesitmeny}} \times \text{Targyevi teljesitmeny}$
* **Évek száma összege (degresszív):** $n$ éves élettartamnál a nevező $S = 1 + 2 + \dots + n = \frac{n(n+1)}{2}$. Az első használati év szorzója $\frac{n}{S}$, a másodiké $\frac{n-1}{S}$ stb.

> [!tip] Tört év csapda az évek száma összegénél!
> Ha a gépet **július 1-jén** szerezték be, akkor a következő naptári évbe **két különböző használati év fele-fele** lóg bele! Mindig számold ki külön az 1. és a 2. használati év teljes ÉCS-jét, és vedd mindkettőnek a felét (6/12-ét), majd add össze őket.
> *Ne feledd:* **Telekre és képzőművészeti alkotásokra nem számolunk el ÉCS-t!**

### Tárgyi eszköz értékesítése (3 lépés)
Mindig az **Egyéb bevételek / Egyéb ráfordítások** számlákon keresztül könyveljük (soha nem Árbevétel/ELÁBÉ!):
1. **Bruttó érték kivezetése:** `T Egyéb ráfordítások – K Tárgyi eszközök bruttó`
2. **Halmozott ÉCS kivezetése:** `T Tárgyi eszközök halmozott ÉCS – K Egyéb ráfordítások`
3. **Eladási ár elszámolása:** `T Vevők / Pénztár – K Egyéb bevételek` *(Selejtezésnél ez a 3. lépés elmarad.)*

### Funkcióanalízis
Forgalmi költséges eljárásban a költségszámlákon (`K`) összegyűlt összegeket a feladatban megadott kulcsok alapján szétosztjuk a **Közvetlen**, **Adminisztratív** és **Értékesítési** ráfordítások (`R`) között, majd a zárás során kinullázzuk a `K` számlákat.

---

## 5. Céltartalékok, Deviza, Fordulónap utáni események (11. hét)

> [!definition] Céltartalék
> Olyan **bizonytalan összegű vagy bizonytalan esedékességű kötelezettség**, amely múltbeli (tárgyévi) eseményből ered, és várhatóan jövőbeli gazdasági erőforrás-kiáramlással (fizetéssel) jár.

* **A 3 klasszikus eset:** (1) Garanciális javítások/cserék, (2) Folyamatban lévő peres ügyek várható kártérítése, (3) Átszervezés/végkielégítés – **de csak arra a dolgozóra, akivel dec. 31-ig hivatalosan közölték a döntést!**
* **Állományváltozás:** Ha tavalyról már van céltartalék (pl. garanciára), csak a szükséges és a meglévő összeg különbözetét könyveljük!

| Szempont | Értékvesztés | Céltartalék |
| :--- | :--- | :--- |
| **Mérlegoldal** | **Eszköz** (csökkenti az eszközt) | **Forrás** (növeli a kötelezettségeket) |
| **Lényeg** | Kevesebbet ér a meglévő vagyonom | Valószínűleg fizetnem kell a jövőben |
| **Példák** | Kétes vevők, készlet NRÉ leírás | Garancia, peres kártérítés, bejelentett végkielégítés |

### Devizás tételek árfolyamai
* **Bekerülés (számla rögzítése):** MNB árfolyam (ha a számviteli politika ezt írja elő).
* **Forintszámláról történő kiegyenlítés:** Banki **eladási** árfolyam (ha fizetünk szállítónak) vagy banki **vételi** árfolyam (ha vevő fizet nekünk). A könyv szerinti érték és a fizetett forint közötti különbség árfolyamnyereség/veszteség (`Pénzügyi bevétel/ráfordítás`).
* **Devizaszámláról történő kiegyenlítés:** A devizabetét **könyv szerinti árfolyamán** csökkentjük a devizaszámlát, a szállítót pedig a saját könyv szerinti árfolyamán.
* **Év végi átértékelés (dec. 31.):** Minden nyitott devizás monetáris tételt (devizabetét, külföldi vevő, külföldi szállító) átértékelünk a **december 31-i MNB árfolyamra**. Az árfolyamkülönbözeteket **összevontan** (nettóban) mutatjuk ki az eredményben (ha nettó veszteség: *Pénzügyi ráfordítás*, ha nettó nyereség: *Pénzügyi bevétel*).

### Mérlegfordulónap utáni események
* **Módosító esemény (könyvelni kell 20X1-re):** Olyan információ, amely a dec. 31-én már fennálló állapotot pontosítja (pl. januári vevőcsőd/felszámolás, januári nagy veszteséges készleteladás).
* **Nem módosító esemény (NEM könyveljük, csak kiegészítő megjegyzés):** Januárban bekövetkezett új esemény (pl. januári tűzkár/árvíz, februári közgyűlési osztalékdöntés).

---

## 6. Összköltséges eljárás és Direkt Cash Flow (12. hét)

### Összköltséges eredménykimutatás (STKÁV)
* Év közben a költségeket **költségnem (fajta) szerint** könyveljük (Anyagköltség, Bérköltség, Bérjárulék, ÉCS) az *Összesen* oszlop alapján.
* **Nincs** évközi saját termelésű készletmozgás-könyvelés és nincs funkcióanalízis.
* Év végén a Befejezetlen termelés és a Késztermék számlát „ráállítjuk” a záró értékre az **STKÁV** (*Saját termelésű készletek állományváltozása*) segítségével:

$$\text{STKÁV} = \text{Záró készlet} - \text{Nyitó készlet}$$

* Ha a készlet **nőtt** ($\text{STKAV} > 0$): **eredményjavító** $\rightarrow$ `T Készlet (E) – K STKÁV (R)`.
* Ha a készlet **csökkent** ($\text{STKAV} < 0$): **eredményrontó** $\rightarrow$ `T STKÁV (R) – K Készlet (E)`.

### Direkt Cash Flow

> [!definition] Pénzeszköz egyenértékes
> Olyan rövid lejáratú (jellemzően 3 hónapon belüli lejáratú), nagy likviditású befektetés, amely könnyen, ismert összegű pénzeszközre váltható, és értékváltozásának kockázata elhanyagolható (pl. 2 hónapos banki lekötés).

> [!danger] A Direkt Cash Flow aranyszabálya
> **Kizárólag a tényleges pénzmozgás számít!** Ami nem jár pénzmozgással (ÉCS, apport, még ki nem fizetett számla, készletváltozás, hitelszerződés aláírása), vagy csak pénzeszközök közötti átrendezés (készpénzfelvétel, 2 hónapos lekötés), az **Egyik sem (0)**!

| Cash Flow kategória | Tipikus tételek (BCE szabályok szerint) |
| :--- | :--- |
| **Működési (Operatív) CF** | Vevőtől befolyt pénz, szállítónak fizetett pénz, bér/járulék utalás, **fizetett társasági adó**, **fizetett késedelmi pótlék**, bérleti díj fizetése, banki számlavezetési díj. |
| **Befektetési CF** | Tárgyi eszköz / immateriális jószág (szoftver, bérleti jog) **kifizetett** beszerzése vagy **befolyt** eladási ára, **kapott kamat**, **kapott osztalék**, másnak adott hosszú lejáratú kölcsön. |
| **Finanszírozási CF** | Hitelfelvétel, hiteltörlesztés, **fizetett hitelkamat**, tőkeemelésre befolyt pénz (ázsióval együtt), tőkeleszállításkor kifizetett pénz, **kifizetett osztalék**. |

---

## 7. Vizsga-ellenőrző tesztkérdések

> [!faq]- Egy társaság 20X1. december 15-én kifizette a következő év első félévére (20X2. jan. 1. – jún. 30.) vonatkozó 600 eFt + 25% áfa összegű biztosítási díjat. Milyen év végi elhatárolást kell könyvelnie 20X1. december 31-én?
> **Aktív időbeli elhatárolás (AIE) képzése 600 eFt összegben** (`T AIE – K Biztosítási díj ktg. 600`).
> *Magyarázat:* A teljes összeg a következő évet terheli, ezért ki kell venni az idei költségekből (eredményjavító $\rightarrow$ AIE), és az ÁFÁ-t soha nem szabad elhatárolni!

> [!faq]- Egy 1 000 eFt könyv szerinti értékű árukészlet várható eladási ára 1 100 eFt. Az értékesítéshez 20% ügynöki jutalék és 10% adminisztratív költség kapcsolódik. Mennyi lesz a készlet mérlegértéke és az eredményhatás?
> **Mérlegérték: 880 eFt; Eredményhatás: -120 eFt (Közvetlen ráfordítás).**
> *Magyarázat:* Az NRÉ számításakor csak az értékesítési költséget (20% jutalék = 220 eFt) vonjuk le, az adminisztratív költséget NEM! Így $\text{NRE} = 1100 - 220 = 880\text{ eFt}$, ami kisebb, mint az 1 000 eFt-os KSZÉ, ezért 120 eFt értékvesztést kell elszámolni.

> [!faq]- Melyik két esemény minősül módosító eseménynek a 20X1-es beszámoló szempontjából: (a) 20X2. januári tűzkár a raktárban, (b) 20X2. januári vevőcsőd egy 20X1-es követelésnél, (c) 20X2. februári közgyűlési osztalékdöntés, (d) 20X2. januárban a könyv szerinti érték alatt eladott 20X1-es készlet?
> A **(b) és a (d)** a módosító események.
> *Magyarázat:* Mindkettő olyan, december 31-én már meglévő eszköz (vevőkövetelés, készlet) valós értékét pontosítja, amelynek a problémája már év végén fennállt. A tűzkár és az osztalékdöntés 20X2-es új események, így nem módosítják a 20X1-es számokat (legfeljebb a kiegészítő megjegyzésekben szerepelnek).

> [!faq]- A direkt Cash Flow kimutatásban hová sorolandó: (1) a kifizetett hitelkamat, (2) a kapott osztalék, (3) a fizetett társasági adó, és (4) a bankszámlán lévő összeg 2 hónapos lekötése?
> 1. **Kifizetett hitelkamat:** Finanszírozási CF (–)
> 2. **Kapott osztalék:** Befektetési CF (+)
> 3. **Fizetett társasági adó:** Működési CF (–)
> 4. **2 hónapos banki lekötés:** Egyik sem (pénzeszköz és pénzeszköz-egyenértékes közötti belső átrendezés).

> [!faq]- Egy vállalkozás decemberben bejelentette 3 dolgozójának, hogy januárban elbocsátja őket (végkielégítésük 600 eFt/fő), további 2 dolgozóval pedig csak februárban közlik ugyanezt. Mekkora céltartalékot kell képezni december 31-én?
> **1 800 eFt-ot** ($3 \times 600\text{ eFt}$).
> *Magyarázat:* Végkielégítésre csak akkor képezhető céltartalék, ha a kötelmet a mérlegfordulónapig (dec. 31-ig) már hivatalosan közölték az érintett dolgozókkal.