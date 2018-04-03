= Přiřazení funkce tlačítku =

Tlačítka jsou číslovaná 1..16, podle polohy v tlačítkové matici. Jako pokyn k činnosti se bere '''změna''' sepnutého stavu tlačítka, tedy sepnutí i rozepnutí. Každý taková pokyn může spustit jednu nebo více *sekvencí* činností - akcí. Nemusí spustit nic - např. rozepnutí tlačítka, které na 100 sekund rozsvítí lampy nemusí mít přiřazenou žádnou činnost.

Každá '''definice''' má své číslo, může jich být max. 63. Zadáním již použitého čísla definice se stará definice '''přepíše''' nově zadanými údaji pro spuštění a novou sekvencí akcí. 
<blockquote><code>
   DEF:x:y
</code></blockquote>

kde "x" je pořadové číslo tlačítka a "y" je způsob reakce na něj. Základní dva režimy jsou:

;d,c,1,+ 
: (down, closed) reakce na *sepnutí* tlačítka, provedou se stanovené akce
;u,o,0,-
: (up, open) reakce na *rozepnutí*, provedou se stanovené akce

Protože např. přepínač (typicky) pákou signalizuje polohu a jinak jen ovládané zařízení zapíná a vypíná, nebo přepíná mezi 2 stavy, je zavadený speciální režim provádění "reverz", který při '''rozepnutí''' tlačítka provede akce s "opačným" efektem:
* pro každou akci OUT (on, off, blik) příslušný výstup '''vypne'''
* pro posun serva L nebo R provede posun do opačné polohy
* akce WAT a řídící povely (viz dále) se ignorují
Poslední možnost, co provést při reakci na tlačítko ja ukončení sekvence akcí; nikoliv "reverz", ale okamžité ukončení všech činností. To značí, ze výstupy zůstanou tak jak byly v okamžiku reakce (sepnuté, rozepnuté, blikající), serva zůstanou ve své poloze atd.

Tyto zvláštní režimy nařídíme pomocí:
;T
: "toggle". Změna stavu tlačítka provede akce. 
;A
: sepnutí tlačítka provede akce. Rozepnutí provádění přeruší, ale nevrátí zpět.
;B 
: sepnutí tlačítka provede akce. Rozepnutí tlačítka provede reverz. Ideální pro přepínače.
;R
: První sepnutí tlačítka provede akce. Druhé sepnutí provede "reverz". Rozepnutí tlačítka se ignoruje. Vhodné pro situace, kdy se jedním stiskem něco provede a druhým stiskem totéž zruší.

Akce v sekvenci se zpracovávají jedna po druhé - pokud nějaká akce běží delší dobu (přestavování serva, určitý počet bliknutí světel), další akce v pořadí se spuští až po dokončení předchozí. Pokud chcete, aby se akce zpracovaly ihned (je-li to možné), připište na konec definice ":N".

Příklad začátku definice:
<blockquote>
DEF:1:+:N
</blockquote>
Reakce na tlačítko 1, jeho stisk (+), nečekáme na dokončení.

== Přidávání akcí ==
Po úvodním příkazu DEF se *všechny* příkazy zaznamenají jako akce do příkazové sekvence. Vypíše-li příkaz chybu, nezaznamená se. Počet akcí je omezen na 16. Zadaná příkaz se ihned provede - netýká se příkazů čekání a řízení. Záznam se ukončí příkazem 
<blockquote>
FIN
</blockquote>
který ukončí definici a zapíše ji do EEPROM.

Pokud se spletete, mohou se hodit tyto pomocné příkazy:
;BCK
: back, smaže poslední zaznamenanou akci, můžete ji napsat znova. 
;ERR
: zruší celou definici, neuloží ji. Pokud se přepisovala stará definice, použitím ERR zůstane původní obsah.

= Více sekvencí =
Definice jsou číslované, je možné více definic (sekvencí) přiřadit stisku (rozepnutí) téhož spínače. V takovém případě se provedou (zahájí provádění) '''všechny''' definice, které odpovídají spínači, začnou se vykonávat zároveň; první akce se vykonají v pořadí čísel svých definic. Vykonávání dalších akcí v sekvencích pak závisí na čekání na dokončení těch předchozích.

== Příklady ==
Příklady - jednotlivé akce vysvětlím blíže dále.
<blockquote><pre>
DEF:1:B
MOV:1:L
FIN
</pre></blockquote>
Po stisku tlačítka 1 se servo 1 přestaví do polohy "vlevo". Po rozepnutí tlačítka se přestaví opět vpravo.

<blockquote><pre>
DEF:1:B:N
OUT:1:F:1
WAT:100
MOV:1:L
MOV:2:L
FIN
</pre></blockquote>
Po stisku tlačítka 1 
# začne výstup 1 blikat podle stylu 1. 
# Počká se 100*50ms. 
# Pak se servo 1 a 3 otočí do polohy vlevo - tato dvě serva se mohou pohybovat najednou. "N" na konci definice značí, že se nečeká na dokončení pohybu serva 1, servo 3 se začne pohybovat také. 
Příklad použití - přejezdové výstražníky se závorami.

<blockquote><pre>
DEF:2:+
OUT:2:1
BCK
OUT:3:1
FIN
</pre></blockquote>
Zde je vidět oprava, kdy při se uživatel při zadání příkazu OUT spletl, a chybu opravil pomocí BCK a opětovného zadání. Sekvence má pak 1 akci - <code>OUT:3:1</code>

== Omezení ==
Z důvody úspory délky programu jsem vypustil z programu část algoritmu pro správu paměti akcí - při opakovaném definování, vymazávání atd se může stát, že se paměť pro ukládání sekvencí vyčerpá ačkoliv počet "živých" akcí bude nižší než kapacita. V takovém případě doporučuji tento postup:
* provést DUMP
* uložit výsledek
* provést CLR, smazat všechno nastavení
* z uloženého výsledku vykopírovat nastavení zpět
Při výmazu nastavení se vymažou všechny tabulky a při opětovné konfiguraci se znovu použijí předtím nevyužitelné oblasti paměti.

