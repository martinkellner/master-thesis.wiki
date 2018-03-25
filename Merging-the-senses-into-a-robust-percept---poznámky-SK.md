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