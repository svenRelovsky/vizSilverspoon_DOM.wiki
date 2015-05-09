1. Spustenie aplikácie v prípade nezadaných prepínačov, inak sú povolené prepínače: 
<begin>
 * (-i) cesta k vstupnému súboru
 * (-o) cesta k výstupnému súboru
 * (-r -b -c) typ dosky (možnosti: Raspberry Pi B+, Beaglebone Black, CubieBoard(ak existuje))
 * (-svg, -html) typ vystupu(.svg alebo jednoduche html)
 * (-h) help pre vypisanie prepinacov
</begin>
2. Načítanie vybranej dosky
3. Načítanie vstupného XML
4. Parsovanie vstupného XML
5. Vykreslenie šípky od vstupného pinu (element from uri) ku symbolickému zapojeniu komponent
6. Vykreslenie cesty predstavujúcej symbolické zapojenie
7. Vykreslenie šípky od symbolickému zapojeniu komponent ku výstupnému prvku - pin alebo ethernet(posledné to uri)
8. Uloženie do výstupného súboru
9. Vykreslenie v prípade gui/výpis potvrdenia úspešného behu v prípade terminálu
