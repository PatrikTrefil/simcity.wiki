Program je rozdělen na 3 scény.

1. Scéna s úvodní obrazovkou
2. Herní scéna
3. Scéna informující uživatele o prohře

Scény 1 a 3 obsahují pouze prvky uživatelského rozhraní měnící scény.
Tyto prvky pracují se systémem ukládání hry, které bude blíže popsán později.

Scéna 2 obsahuje veškeré prvky, které umožňují uživateli ovlivňovat simulaci města.
K dispozici jsou prvky pro změnu daňové sazby, editaci mapy, vylepšení městské hromadné
dopravy a ovlivnění rychlosti času. Tyto prvky spouští kód v hlavním vlákně a přímočaře
editují příslušné objekty herní simulace, které jsou popsány níže.

## Simulace města

Simulace probíhá ve více vláknech a probíhá po jednotlivých krocích. V každém kroku
se simulují první paralelně všichni občané a poté paralelně všichni turisté.
Mezi kroky se řeší vstupy od uživatele jako editace mapy apod. v hlavním vlákně.
Paralelizace je řešena pomocí thread poolu a nepoužívá nic z UnityEngine, jelikož
třídy a metody z tohoto jmenného prostoru nejsou thread-safe. Výpočet proběhne paralelně
na pozadí a poté se v hlavním vlákně propíší změny do uživatelského rohraní.

Paralelizace pohybu na mapě je řešena pomocí zámků jednotlivých polí. Pro prevenci
deadlocků zamykáme vždy ve stejném pořadí. Jako uspořádání se používá uspořádání polí
dle souřadnic. Primárně se řadí podle souřadnice x (horizontální osa) a sekundárně podle
souřadnice y (vertikální osa). Finanční transakce se také řeší pomocí zámků.

Chování občanů a turistů je implementováno pomocí nekonečných iterátorových metod.
Díky tomuto není třeba řešit implementaci stavového automatu a kód je přehledný a čitelný.

Herní čas je implementován pomocí třídy Time z Unity. Jedna sekunda v reálném světě odpovídá
jedné herní minutě. Jeden krok simulace odpovídá jedné herní minutě. Čas lze pozastavit, či
zrychlit.

Mnoho pravidelných událostí, které nemělo smysl paralelizovat, jako pravidelná platba
za provoz silnic, či městské hromadné dopravy jsou implementovány pomocí *Unity coroutines*.

Občané a turisté obsahují náhodná jména. Tato jména jsou náhodně generovaná pomocí knihovny
[Faker.Net](https://github.com/Kuree/Faker.Net).

## Ukládání hry

Stav hry se serializuje do formátů json a ukládá se do persistentního uložiště aplikace.
Aktuálně je možno mít uloženou pouze jedinou hru. Hra se neukládá automaticky, je třeba
to udělat manuálně. Po prohře se smaže veškerý uložený obsah.

Po načtení hry všichni občané začínají ze své residence nezáleže na tom co dělali při uložení hry.
Toto je dáno technickými limity iterátorových metod. Různé překladače C# generují různý kód
při překládání iterátorových metod, není tedy jasné, jakým způsobem by se měla data o stavu
automatu serializovat. Z tohoto důvodu se neukládají ani data o turistech.