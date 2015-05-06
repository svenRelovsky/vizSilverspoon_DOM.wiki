1. Spustenie aplikácie v prípade nezadaných prepínačov, inak sú povolené prepínače: 
<begin>
 * (dopln_prepinac) cesta k vstupnému súboru
 * (dopln_prepinac) cesta k výstupnému súboru
 * (dopln_prepinac) typ dosky (možnosti: Raspberry Pi B+, Beaglebone Black, CubieBoard(ak existuje))
 * (dopln_prepinac) typ vystupu(.svg alebo jednoduche html)
</begin>
2. Načítanie vybranej dosky
3. Načítanie vstupného XML
4. Parsovanie vstupného XML
5. Vykreslenie šípky od vstupného pinu (element from uri) ku symbolickému zapojeniu komponent
6. Vykreslenie cesty predstavujúcej symbolické zapojenie
7. Vykreslenie šípky od symbolickému zapojeniu komponent ku výstupnému prvku - pin alebo ethernet(posledné to uri)
8. Uloženie do výstupného súboru
9. Vykreslenie v prípade gui/výpis potvrdenia úspešného behu v prípade terminálu
