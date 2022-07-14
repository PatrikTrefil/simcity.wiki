# Specifikace zápočtového programu - Simcity

Cílem je implementovat hru podobnou [Simcity](https://en.wikipedia.org/wiki/SimCity).

## Fungování hry

- V průběhu hry se simuluje ekonomika a doprava města.
  - Město získává peníze z daní nákupů a výplat občanů. Čím vyšší jsou daně, tím větší pravděpodobnost, že se lidé
    odstěhují, a menší pravděpodobnost, že se lidé přistěhují.
- Hráč může ovlivnit rychlost simulace, či ji pozastavit.
- Hráč může ovlivňovat rozložení mapy stavěním/bouráním residencí, obchodů a cest.
  - Každá cesta má úroveň 1-5. Čím vyšší úroveň cesty, tím hustší dopravu zvládá. Čím vyšší je úroveň cesty, tím
    dražší je její provoz (město platí pravidelně fixní částku)
- V průběhu hry mohou nastat náhodné události jako přírodní katastrofy, které ovlivňují chování města a jeho finance.
- Uživatel může svou hru uložit do souboru a naopak hru z souboru načíst.
- Simulace běží _paralelně_.
- Město mohou navštěvovat turisté. Hráč bude mít v průběhu hry příležitosti investovat peníze
  pro zlepšení cestovního ruchu a tím zvýšit počet turistů navštěvující město.
- Hra začíná s prázdnou mapu, 0 obyvateli a s přiměřenou částkou pro hráče na začátek.
- Hra končí v případě, že město přijde o všechny peníze.
- Chování jednotlivých občanů města je implementováno pomocí _iterátorových metod_.
- Občan se chová následovně:
  - Přes den jde pravděpodobně do práce, pokud existuje pracovní místo, kam může dojet po cestě.
  - Přes den může jít nakupovat, pokud existuje obchod, kam může dojet po cestě.
  - Přes den může odpočívat.
  - Přes noc spí.
  - Občan se může odstěhovat.
  - Občan může zemřít (pravděpodobnost se zvyšuje s jeho věkem).

## Uživatelské rozhraní

- Hráč má k dispozici mapu, kde může stavět nové struktury a také je vylepšovat.
- Hráč vidí finanční stav města, počet obyvatel, počet turistů.
- Hráč vidí aktuální čas ve hře.

## Volitelné

- Hráč může investovat do nemocnic za účelem snížení šance na úmrtí občanů.
- Hráč může investovat do vzdělání za účelem zvýšení příjmů občanů.
- Hráč může postavit letiště za účelem zvýšení počtu turistů.
- Hráč může investovat do městské hromadné dopravy a tím vylepšit vlastnosti všech cest. Městská hromadná doprava
  má úrovně 1-5. Čím vyšší úroveň městské hromadné dopravy, tím dražší je její provoz.
