# Learning Multisensory Integration and Coordinate Transformation via Density Estimation
_spracovanie článku_ 
## Úvod
Ľudská myslel dostáva informácie z viacerých objektoch. Napríklad pri snahe chytiť objekt, dostávame vizuálnu a proprioceptivnu informáciu. Ak by boli tieto dve informácie nekonečne presne, tak môžeme jednu zahodiť, ale to samozrejme nie je reálne, takže zahadzovanie akýchkoľvek informácií nebude najlepší spôsob. V bayesovej štatistike to znamená, že aposteriórna pravdepodobnosť stimulu daného aktivitou integrovaných neurónov bude zodpovedať aposteriórnu vstupného signálu. Kódovanie aposterióru pre každý stimul, v integrovaných neurónoch je nevyhnutné, pretože distribúcia obsahuje informácie o dôveryhodnosti odhadu.

* Pri viacerých multi-senzorických infomaciach (vstupoch) sa zdá, že ľudská myseľ vyberá akcie na základe vrcholu optimálnej aposteriórnej distribúcie nad daným stimulom.
* Viaceré štúdia naznačujú, že integrácia je učená a daný model je učení bez učiteľa. 

* Model sa učí, ako kombinovať optimálne signály z viacerých populácii, ako aj apriórnej informácie, kódovanie najpravdepodobnejšieho odhadu a dôvery v to cele, aj kde vzťahy medzi priestormi signálov sú nelineárne a kde ich vzťah je sprostredkovaný pomocou inej premennej

Cieľ je naučiť distribúciu dát (aktivity populácií vizuálnych a somatosenzorických neurónov, počas toho, ako hlásia pozíciu ruky v ich receptívnych priestoroch) na základe množiny parametrov (synoptické sily) a množiny nepozorovaných parametrov (smer prúdenia, integrácia neurónov). Použitá bola RBM.

## Výsledky
Sieť, kt. bola učená vykonať integračný tak, bude prenášať všetky vstupné informácie (R) o danom stimule (S) na ‚downstream ‘ (skryte alebo multisenzoricke) neuróny (V). V štatistickom zmysle integrácia vyžaduje, že aposteriórna distribúcia nad stimulom (S), daná aktivitou skrytých jednotiek (V), potom p(S|V) zodpovedá aposteriórnej distribúcii nad stimulom daným dvoma vstupmi, p(S|R).

* Ukázať, že tato sieť úspešne integruje jej vstupy, potrebujeme ukázať, že priemer a odchýlka môžu byt získane z multisenzorických neurónov, resp. že sa naučia kódovať optimálnu polohu stimulu a dôveru v tuto pozíciu
* Úloha transformácie môže byť preformulovaná na úlohu odhadu hustoty latentných premenných




 
