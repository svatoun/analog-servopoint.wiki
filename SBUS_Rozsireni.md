# Rozšíření SCOM
SCOM je jednoduchá komunikační sběrnice, po které Analogové TCO posílá příkazy / povely jednotlivým zařízením pod kolejištěm. **ServoPoint** povely interpretuje jako by bylo stisknuté tlačítko s číslem přijatého povelu. 

Toto rozšíření vyžaduje **alternativní SW**, který je ve větvi "feature/rs485_input" a zároveň ruší vstup z tlačítek. Na konektor COLS se připojí pomocná deska SBUS, konektor ROWS se ponechá nezapojený.

Sběrnice SBUS se rozvádí pomocí UTP kabelu s RJ12 koncovkami. Rozbočení pod kolejištěm lze provést pomocí rozbočky XPressNet.

# Konfigurace SCOM
Každé zařízení na sběrnici SCOM má svou adresu. Ovladač TCO, který pracuje v pultu má standardně adresu 1. Jednotlivé ServoPointy nebo další klienti musí mít každý svou unikátní adresu. Budou-li mít 2 klienti adresu shodnou, budou se jejich odpovědi na společném médiu mixovat a poškodí se - sice asi akce vykonají, ale TCO bude hlásit chyby.

SCOM adresa se nastaví pomocí příkazu
<blockquote>
XDR &lt;adresa>
</blockquote>
Například
<blockquote>
XDR 3
</blockquote>
Standardně je adresa nastavena na 2. Další konfigurace podpora SCOM nemá. Přiřazení kódů příkazů k tlačítkům ovládacího pultu se děje v konfiguraci TCO.

## Schema
![Schema](tco-commheader-pins-schema.png)

## Navrh plošného spoje
![Plošný spoj](tco-commheader-pins.png)
[Plošný spoj jako PDF ke stažení](servopoinB3.pdf)

## Osazovací plán
![Osazovací plán](tco-commheader-pins-osaz.png)

