= Propojení =
Nastavení ServoPointu se provádí pomocí počítačového terminálu pomocí USB kabelu. Arduino Nano má na desce miniUSB konektor, který se připojí k počítači a programy např. Minicom (Linux) nebo Hyperterminál (Windows) je možné ServoPoint ovládat a nastavovat. Při připojení kabelu, nebo spuštění komunikačního programu '''může dojít k resetu''' Arduina - nejedná se o závadu. Arduino má samostatné napájení z desky, po odpojení USB kabelu zůstává v činnosti.

= Komunikační programy =

Příkazy se zadávají z klávesnice počítače (PC, notebook, ...) prostředníctvím obslužného programu - terminálu. Na Windows doporučuji použít program Hyperterminál, na Linuxu Minicom. Nastavení komunikačního portu je:
* rychlost přenosu 57600bit/s
* 1 stop bit
* bez parity
Pro Windows může být nutné použít čínské ovladače pro neorigiální Arduina - viz např. zde (TBD).

Program minicom spustíme jako 
minicom -D /dev/ttyUSBxxx -b57600
kde "ttyUSBxxx" je příslušný emulovaný sériový port.

Je vhodné vypnout "místní echo", arduino opakuje na výstupu přijaté znaky. Po nastavení komunikačního portu pro jistotu resetujte Arduino tlačítkem - terminál by měl vypsat nějaké statistiky.

= Zadávání příkazů =
Příkazy se zadávají jako celé řádky, ukončené klávesou ENTER. Příkazy jsou vždy 3znakové, u některých následují upřesňující parametry. POZOR - příkazy se od parametrů a parametry od sebe navzájem oddělují znakem dvojtečky (:).

Nejjednodušší příkazy jsou
;INF
: vypíše stav
;RST
: provede reset Arduina, podobně jako odpojení napájení
;CLR
: snaže veškerá nastavení
;DMP
: vypíše veškerá nastavení v příkazové formě

Jako příklad (podrobnosti viz dále) uvádím příkaz pro zapnutí spínaného výstupu 1, který se zároveň zobrazuje na diodě vestavěné do desky Arduina:
<blockquote>
OUT:1:1
</blockquote>
Po odeslání ENTER se rozsvítí zmíněná dioda, na výpisu příkazu INF se objeví u stavu výstupů na první pozici (výstup č.1) jednička.

