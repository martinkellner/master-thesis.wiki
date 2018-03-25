### Poznámky ku článku:
## Merging the senses into a robust percept 
_(Marc O. Ernst and Heinrich H. Bulthoff)_

**Mozog využíva pri vnímaní vonkajšieho prostredia viaceré zdroje senzorických informácií, ako napr. dotyky, pohľad, zvuk, ... atď. Všetky tieto zdroje informácií sa zlučujú do vnemu. Tento článok sa práve zaoberá mechanizmami zlúčovania zmyslov v mozgu.**

Klúčom ku robustnému vnímaniu prostredia je kombinácia a integrácia viacerých zdrojov senzorických informácií, pretože jednotlivé zdroje sami o sebe nepostačujú. Ukázalo sa, že ľudia kombinujú informácie na základe dvoch všeobecných stratégií:
* Senzorická kombinácia - maximalizácia informácie získanej z viacerých zdrojov senzorických informácií.
* Senzorická integrácia - redukcia rozptylu pozorovaní za účelom zvýšenia spoľahlivosťi.

## Senzorická kombinácia

Mozog neustále zbiera informácie o prostredí, aby odstránil nejednoznačnosť, ktoré môžu vzniknúť v prípade, že neexistuje zdroj informácie, ktorá by situáciu rozlíšila. Informácie sú kombinované, môžu sa navzájom dopĺňať.

### Použitie predchádzajúcej informácie

Žiadnej senzorický signál, sám o sebe, nemôže poskytnúť informáciu o 3D priestore, preto sa "zbierajú"  ďalšie informácie. No pre interakciu s prostredím je potrebná reakcia, teda sa musí vyhrať možnosť, čo sa urobí. Otázka je potom, ako mozog príde k rozhodnutiu, ak problém je zlé vnímanie sitácie. Riešenie nejasnosti je, že mozog používa obmedzenia v zmysle informácie, ktorá je použitá a znalosti založenej na predchadzajúcej informácií.   

## Senzorická integrácia

Informácie z rôzných zmyslových organov môžu byť integrované, tak že je formovaný premyslený multisenzorický vnem. 
Ak máme neustále informácie o objekte dané zrakom a hmatom, tak ktorá informácie hovorí, ako veľký je objekt? Odpoveď je, že informácie sa integrujú.

Ukázalo sa, že vizuálna informácia má väčší vplyv oproti dotyku, alebo iným zmyslom. No v niektorých prípadoch dominujú iné zmyslové orgány. Je teda známe hypotéza, že dominuje, ten orgán, ktorý je najpresnejší a najvhodnejší v danom prípade. Zrak, napríklad, dominuje pri priestorovom spracovaní. 

###  Model najväčšej vierohodnosti pozorovania

Integrované pozorovanie je suma váhovaných čiastočných pozorovaní. Váha čiastočneho pozorovania je úmerná jej inverznej variancii. Váhy by teda mali brať do úvahy kvalitu informácie. Aj keď by boli váhy zvolené zle, tak je integrácia vyhodnejšia ako jednotlivé pozorovania.

### Neuronové modely pre senzorickú integráciu

Pre integrovanie signálov optimálne, pozorovateľ musí poznať varianciu pozorovaní. Existujú dva spôsoby ako dosiahnuť túto informáciu:
* variancie sú učene na základe v minulosti vykonaných pozorovaní
* sú určené online počas vnemového rozhodovania  

Prvý možnosť je málo pravdepodobná. Aj keď by mohli existovať interpolácie, aj tak je online prístup viac pravdepodobný.

Tu sa naskytujú aspoň dve možnosti, ako určiť variancie online. Variancia može byť určená na základe sledovania kolísania odpoveďe na signál, buď cez nejaký časový úsek alebo cez populáciu nezávislých neurónov. Spôsob cez časovú periódu je ale len kvázi-online, pretože to može zodpovedať len dočasnému integračnému oknu. Pohľad na celú populáciu neurónov je preto najviac primeraný spôsob. 

On-line určenie variancie by sa dalo dosiahnuť použitím kódov populacie, ktoré uvažujú nejaké populáciu neurónov citlivé na určitú vlastnosť objektu, povedzme jeho orientáciu. Každý neurón má inú uprednostňovanú orientáciu, na ktorú je maximálne naladený a reaguje menej na všetky ostatné orientácie. Aktivita obyvateľstva, stimulovaná s určitou orientáciou, bude mať jasne definované maximumálne označenie tejto orientácie a tiež nejaké varaincie. Pre každý relevantný senzorický signál môže existovať populácia neurónov, a vynásobením dvoch takýchto populačných aktivít pre dva signály bude mať za následok celkovú odpoveď, ktorá má vlastnosti modelu integrácie MLE. 

## Mimo senzorickú integráciu

* Pozorovania so korelovanou 'noise' distribuciou
* Integrácia nesúhlasných/protichodných signálov

## Záver

Optimálne fungovanie systému musí mať on-line prístup nielen k zmyslovému odhadu, ale aj k jeho spoľahlivosť.