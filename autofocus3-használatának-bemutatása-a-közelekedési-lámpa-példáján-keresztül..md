# autofocus3 használatának bemutatása a közelekedési lámpa példáján keresztül.
<h1 align="center">AutoFOCUS 3 traffic light example</h1><br>
Nyissuk meg az autofocust<br>
Kattintsunk a File-> New AF3-Project-ra<br>
![](https://github.com/vpeter93/af3/blob/master/images/1.png)<br>
Majd hozzuk létre a projektünk legfontosabb részeit: követelmények, Komponsek és adatok<br>
![](https://github.com/vpeter93/af3/blob/master/images/2.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/3.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/4.png)<br>
A létrejött projekt részeket könnyedén átnevezhetjük, ha jobb egérrel kattintunk rájuk és a rename-re kattintunk. Legalábbis elméletben. Ez a követelmények résznél még működött, de a Component-Architecture-t sehogy sem engedte átnevezni, bármit is írtam be.<br>
<h2>Követelmények</h2><br>
Most foglalkozzunk a követelmények résszel, hozzáadunk az előbb is működő jobb gombos módszerrel egy Glossaryt, Requirement Sources-t és egy Requirements-et.<br>
![](https://github.com/vpeter93/af3/blob/master/images/5.png)<br>
Glossary Entry-k felvétele:<br>
![](https://github.com/vpeter93/af3/blob/master/images/6.png)<br>
Át is nevezhetőek a létrehozott dolgok.<br>
Most töltsük meg a glossaryt tartalommal.<br>
Kitöltjük a Controller definíciját<br>
![](https://github.com/vpeter93/af3/blob/master/images/7.png)<br>
A Traffic entry definícióját is kitöltjük<br>
![](https://github.com/vpeter93/af3/blob/master/images/8.png)<br>
Ha minden igaz, akkor ezzel meg is vagyunk az entrykkel.<br>
Most adjuk meg a requirement sources-nál a követelmények forrásait<br>
A követelmények forrásai lehetnek:<br>
<ul>
    <li>érdekelt felektől (stakeholders)</li>
    <li>külső rendszerekből (external system)</li>
    <li>dokumentumokból (document)</li>
</ul>
![](https://github.com/vpeter93/af3/blob/master/images/9.png)<br>
Esetünkben három külső rendszer van:<br>
<ul>
    <li>gyalogos lámpa(pedestrian light)</li>
    <li>kijelző(Indicator)</li>
    <li>közlekedési lámpa (traffic light)</li>
</ul>
Az ISO 26262 szabvány adja a funkcionális követelményeinket, ezt document típussal vesszük fel.<br>
A general fülön el tudjuk nevezni és megadjuk a leírását<br>
![](https://github.com/vpeter93/af3/blob/master/images/10.png)<br>
A Files fülön akár csatolhatjuk is a dokumentumot, én most be fogom linkelni a szabványt:<br>
![](https://github.com/vpeter93/af3/blob/master/images/11.png)<br>
A leírását és a verzióját is megadhatjuk<br>
![](https://github.com/vpeter93/af3/blob/master/images/12.png)<br>
Mivel a szabvány három részben van fent a weben, ezért mindhárom linket megadjuk:<br>
A link utólag is szerkeszthető, viszont akkor írhatjuk újra a description és a version részt is, mert a program automatán<br> kitörli ezeket.<br>
Most következzenek az érdekelt felek:<br>
<ul>
    <li>A gyalogosok(pedestrian)</li>
    <li>és a rendszer építői(System Architect)</li>
</ul>
Stakeholder típussal hozom őket létre:<br>
Kitöltjük a definíció részeket. Szinonimákat is adhatunk meg egyes dolgokra, a gyalogosra adtunk is<br>
![](https://github.com/vpeter93/af3/blob/master/images/13.png)<br>
Ezzel megvannak a követelmények forrásai is<br>
![](https://github.com/vpeter93/af3/blob/master/images/14.png)<br>
A követelmények:<br>
Létrehozhatunk package-eket, hogy egységbe zárjunk egyes követelményeket. Megadhatunk use-case-eket is, amelyek felhasználói esetek<br>
![](https://github.com/vpeter93/af3/blob/master/images/15.png)<br>
Létre is hozunk két package-et, egyet a követelményeknek, egyet a use case-eknek:<br>
![](https://github.com/vpeter93/af3/blob/master/images/16.png)<br>
Először a Use Cases Package-ben dolgozzuk ki a use case-t<br>
A use case tulajdonságainak nagy része egyszerűen beírható Az actor felvitelét mutatja az alábbi kép:<br>
![](https://github.com/vpeter93/af3/blob/master/images/17.png)<br>
Észrevesszük, hogy Inputokat outputokat nem lehet még a modell nélkül ide beírni, ezekre még visszatérek.<br>
A use case-hez felvehetünk scenariokat is, ezek különféle lefutásai ugyanannak a use case-nek, itt definiálhatjuk, hogy mi egy hibás lefutás vagy egy sikeres.<br>
felvettem a Failure scenario-t a use case-ek között, itt adjuk meg, hogy mit kell tenni vészhelyzet esetén<br>
![](https://github.com/vpeter93/af3/blob/master/images/18.png)<br>
Készítek még egy use case-et „ Activate traffic light to 'red' and pedestrian light to 'go'” néven, ez sikeres scenario<br>
![](https://github.com/vpeter93/af3/blob/master/images/19.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/20.png)<br>
Actort véletlenül se próbáljunk meg dupla kattintással adni a use case-hez, az kiveszi az actorok listájából.<br>
A Branch részben meg tudjuk adni, hogy az adott jelenséget produkálja a rendszer, akkor az előző use case-ekből hova is ugorjon a végrehajtás.<br>
![](https://github.com/vpeter93/af3/blob/master/images/21.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/22.png)<br>
Menjünk tovább az előzőleg létrehozott MSC specification-re, eddig nem tudtuk átnevezni, de ha adunk hozzá MSC-ket erre is képesek leszünk<br>
![](https://github.com/vpeter93/af3/blob/master/images/23.png)<br>
Itt UML szekvencia diagramra hasonlító módon készíthetünk modellt. Itt ismét gondom akadt az inputok és outputok esztétikus elhelyezésével, mindegyik fordítva áll, mint ahogy akartam.<br>
![](https://github.com/vpeter93/af3/blob/master/images/24.png)<br>
Átmenetet úgy lehet behúzni, hogy nyomva tartjuk a Ctrl gombot, belekattintunk az egyik objektumba, majd húzzuk az egeret a másikhoz és végül elengedjük az egér gombját, eddigi észrevételem szerint teljesen véletlen, hogy melyik input/output melyik oldalra kerül, áthelyezni nem tudok őket. <br>
A többi követelmény felvétele<br>
![](https://github.com/vpeter93/af3/blob/master/images/25.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/26.png)<br>
Ezzel néhány apróságot eltekintve elkészültünk a követelményekkel, most térjünk át a Data dictionary-re.<br>
Adatszerkezetek és függvények hozzáadása (Data dictionary)<br>
A Data dictonary-be az oldalsó eszköztárról tudunk elemeket behúzni<br>
![](https://github.com/vpeter93/af3/blob/master/images/27.png)<br>
Nem is időzünk itt sokat, a Properties-ben lehet módosítani a függvények visszatérési értékét/paramétereit és minden egyebet. Figyelem a void kulcsszó itt nem használható. Csak visszatérési értékkel rendelkező, állapotváltozót nem módosító függvényeket hozhatunk létre.<br>
![](https://github.com/vpeter93/af3/blob/master/images/28.png)<br>
Elkészítjük a modellt, ügyelünk a konzisztens elnevezésekre, hogy tudjunk mindenre hivatkozni.<br>

<h2>A modell elkészítése</h2><br>
Három komponensből építkezünk:<br>
<ul>
<li>Controller</li>
<li>Merge</li>
<li>Panel</li>
</ul>
Hozzuk ezeket létre a Component Architecture-ben, új komponensek hozzáadásával:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m1.png)<br>
A properties fülön ezek a komponensek átnevezhetőek, ahogy már a többi modellelemnél is megszokhattuk.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m2.png)<br>
Először elkészítjük a komponensek egymáshoz való viszonyát leíró legfelsőbb komponens diagramot.<br>
Inputok hozzáadása a modellhez az input karika diagramterületre való behúzásával történik:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m3.png)<br>
Az input properties menüjében be tudjuk állítani a típusát és megadhatjuk a nevét is. Típusokból azokat tudjuk használni, amelyeket megadtunk a Data dictionary-ban, vagy választhatunk az int, boolean, double primitív típusok közül.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m4.png)<br>
Ahhoz, hogy az inputból átmenetet húzzunk egy komponensbe, le kell nyomni a Ctrl billentyűt és az egér gombját nyomva tartva tudunk nyilat húzni. Ha nem tetszik az input elhelyezkedése a komponensen, akkor egyszerűen arrébb húzhatjuk fogd és vidd módszerrel:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m5.png)<br>
Az átmenetnek is tudunk nevet adni a properties részben:
![](https://github.com/vpeter93/af3/blob/master/images/m6.png)<br>
Összeraktuk a legfelsőbb komponens diagramot, ne ijedjünk meg az alábbi hibaüzenetttől, az eszköznek igaza van, teddig tényleg gyengén kauzális rendszerünk van, de majd a végén visszatérünk erre:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m7.png)<br>
Csináljuk meg a komponensek belsejét is, a Merge komponensben egy állapotdiagram lesz. Húzzuk is be az eszköztárról:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m8.png)<br>
Az átmentek őrfeltételeiben hivatkozhatunk a ki és bemeneteinkre és használhatjuk a Data dictionary-ben definiált értékéket is egy-egy enumeration típushoz. Ezek furcsamód függvényhívásszerűen vannak jelölve, alább a Present( ) egy lehetséges értéke a Signal típusnak.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m9.png)<br>
A megfelelő átmenetek behúzása után a modell ezen részével nincs több dolgunk, specifikáltuk a Merge komponens működését:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m10.png)<br>
A Contoller komponensbe egy újabb komponenst teszünk Behavior néven, melynek a belsejében majd egy állapotgép lesz.
Elkészült a Behavior, még mindig megkapjuk ugyanazt a hibaüzenetet, ne foglalkozzunk vele:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m11.png)<br>
Húzzunk be az eszköztárról egy újabb state automaton-t a Behavioron belülre. Vegyük fel a közlekedési lámpánk állapotait:<br>
<ul>
    <li>Red</li>
    <li>Yellow</li>
    <li>RedYellow</li></li>
    <li>Green</li>
    <li>Init</li>
</ul>
Majd menjünk a Data State fülre
![](https://github.com/vpeter93/af3/blob/master/images/m12.png)<br>
Itt belső változókat lehet a modellhez hozzáadni. Adjunk is hozzá egy idő(time) int változót az oldalsó Add gombbal:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m13.png)<br>
Váltsunk vissza State automaton nézetre, ott ahol a Data State fület választottuk és hozzuk létre a modellt. A time változóra innentől hivatkozhatunk őrfeltételekben és akciókban is.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m14.png)<br>
Ügyeljünk az eggyel felsőbb szint elnevezéseire, hogy valóban azokat használjuk-e, az én esetemben elfeledtem egy Outputot átnevezni a Behaviornál és most ezért ír hibát. Ügyeljünk a szóközökre is, ha mindent jól elneveztünk és csak arra hivatkozunk, ami valóban létezik, akkor nem kapunk ilyen hibákat.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m15.png)<br>
Ügyeljünk rá, hogy elsőre jó helyre kerüljenek a nyilak és rögtön esztétikus legyen a modell, mert a state automaton-nál hiába próbáljuk átpakolni az elcsúszott inputokat/outputokat a program kissé öntörvényűen értelmezi, hogy hova is tennénk ezeket:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m16.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/m17.png)<br>
A program készítői az állapotgép kezdőállapotát +1 kimenetnek látszó karikával jelölték meg, amiből nem jön ki semmi és nem is megy be.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m18.png)<br>
Ezzel meg is van a sajnálatosan nem túl szép állapotgép. A ki/bemenetek és átmenete pozícionálásra még nem sikerült rájönni.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m19.png)<br>
A következő rész a Panel komponens, ez két külön komponensből fog állni:<br>
<ul>
    <li>A megjelenítő (Display)</li>
    <li>A HAL(Hardware Abstration Layer)</li>
</ul>
Először a komponensek egymáshoz való viszonyát modellezzük le. A hibaüzenetünk még mindig ugyanaz.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m20.png)<br>
A HAL belül egy újabb állapotgép lesz, amiben ismét belső változókra lesz szükségünk, amiket a Data State fülön definiálhatunk:<br>
![](https://github.com/vpeter93/af3/blob/master/images/m21.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/m22.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/m23.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/m24.png)<br>
Ha az eggyel feljebbi szinten mindent tisztességesen elneveztünk, akkor itt semmi hibát nem kaphatunk.
Csináljuk most meg a megjelenítésért felelős Display komponenst. Ennek a belsejében egy operator panel lesz.<br>
![](https://github.com/vpeter93/af3/blob/master/images/m25.png)<br>
Helyezhetünk bele nyomógombot:
![](https://github.com/vpeter93/af3/blob/master/images/m26.png)<br>
És címkéket is:
![](https://github.com/vpeter93/af3/blob/master/images/m27.png)<br>
És persze lámpákat:
![](https://github.com/vpeter93/af3/blob/master/images/m28.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/m29.png)<br>
Végül kezdjünk valamit a hibaüzenettel, ami végig velünk volt modellezés közben:
![](https://github.com/vpeter93/af3/blob/master/images/m30.png)<br>
A hibaüzenetre a megoldás annyi, hogy a Controller Behavior-jánál beállítjuk erősen kauzálisra rendszert és utána már nem szól, hogy gyengén kauzális.
![](https://github.com/vpeter93/af3/blob/master/images/m31.png)<br>
Ezzel el is készült a modell.<br>
Miután a modell elkészült a use case-hez köthetünk egyes modellelemeket, ezt a use case beállításai között tehetjük meg:<br>
![](https://github.com/vpeter93/af3/blob/master/images/29.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/30.png)<br>
Ennek segítségével később ellenőrzhetjük, hogy a modellünk megfelel-e az előzetesen felállított követelményeknek.

<h2>A generátormodell</h2><br>
Az eddigiekben bemutatott modell természetesen azért készült, hogy később ellenőrzött programkód legyen belőle. Ehhez nyújt segítséget nekünk a generátormodell.<br>
Először készítsünk egy új projektet. A Data dictionary és a Component Architecture Root tartalmát minden további nélkül átmásolhatjuk a generátormodellbe. Ezt egyszerűen jobbegér kattintással, majd Copy-val megtehetjük.<br>
![](https://github.com/vpeter93/af3/blob/master/images/g01.png)
Itt már csak a Merge és Controller komponensekre lesz szükségünk, a Display a modell szimulációja miatt kellett csak. A Panelt a generátormodellből törölhetjük.  A buttonB bemenethez viszont adjunk a modellhez még egy bemenetet, hisz ez eredetileg a Display-ből jött.<br>
![](https://github.com/vpeter93/af3/blob/master/images/g011.png)<br>
A következő lépés egy Platform architecture és egy Deployment hozzáadása lesz:<br>
![](https://github.com/vpeter93/af3/blob/master/images/g02.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/g03.png)<br>
A platformhoz adjunk hozzá 2 db Generic_ECU-t és egy Generic_Bus-t<br>
![](https://github.com/vpeter93/af3/blob/master/images/g04.png)<br>
Ezek legyenek ECU0, ECU1. A NET egy Generic_Bus, a bemenetei pedig Generic_BusController-ek

![](https://github.com/vpeter93/af3/blob/master/images/g05.png)<br>

Az ECU-knál bemenetet Generic Sensor, kimenetet Generic Actuator néven találunk, ezeket rátehetjük a komponenseinkre. A Controller és Merge net bemenetei Generic_BusController-ek<br>
![](https://github.com/vpeter93/af3/blob/master/images/g06.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/g07.png)<br>
Az egyes ki és bementek összerendeléseit a Deployment-ben tudjuk beállítani.<br>
![](https://github.com/vpeter93/af3/blob/master/images/g08.png)<br>
Végül összerendeljük a modellbeli ki és bemeneteinket a Sensorokkal,Actuatorokkal,Bus_Controllerekkel.
![](https://github.com/vpeter93/af3/blob/master/images/g09.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/g10.png)<br>
A NET és az ECU0, ECU1 portjait fizikailag is kössük össze:<br>
![](https://github.com/vpeter93/af3/blob/master/images/g11.png)<br>
Ezzel elkészült a generátormodell. A következő lépés az lesz, hogy C kódot generálunk a modellből.
Futtassuk jobb egérrel kattintva a Deployment-re a Run Deployment generator parancsot, majd válasszuk ki a projektet, ahova szeretnénk a kódot tenni.<br>
![](https://github.com/vpeter93/af3/blob/master/images/g12.png)<br>
Storage nézetbe váltva láthatjuk, hogy mit generált a program:
![](https://github.com/vpeter93/af3/blob/master/images/g13.png)<br>
A Modelling nézetre visszatérve futtassuk a Component Architecture Root-on a C kód generátort
![](https://github.com/vpeter93/af3/blob/master/images/g14.png)<br>
Az előzőhöz hasonlóan válasszuk ki a projektet, majd Storage nézetben nézzük meg, hogy mi lett belőle:<br>
![](https://github.com/vpeter93/af3/blob/master/images/g15.png)<br>
Az így elkészült forráskódot megnyithatjuk kedvenc C fordítónkban, vagy ha szeretnénk helyben megnézni, akkor használjuk a beépített text editort:<br>
![](https://github.com/vpeter93/af3/blob/master/images/g16.png)<br>
![](https://github.com/vpeter93/af3/blob/master/images/g17.png)<br>



