1. Spustenie aplikácie v prípade nezadaných prepínačov, inak sú povolené prepínače: 
<begin>
----------MANUAL---------
* -g for graphical GUI
else 
* Arguments that have to be used :
* -i=<path> : filepath to XML configuration file
* -o=<path> : filepath to output file
* -s : to show output file -optional
One of wanted output file types:
* -f=svg or html: for output file saved as svg or html
One of the following arguments for wanted desk type:
* -d=beaglebone or raspberry or cubieboard: for Beaglebone Black, Raspberry Pi B+, or CubieBoard 2
</begin>
2. Načítanie vybranej dosky
3. Načítanie vstupného XML
4. Parsovanie vstupného XML
5. Vykreslenie šípky od vstupného pinu (element from uri) ku symbolickému zapojeniu komponent
6. Vykreslenie cesty predstavujúcej symbolické zapojenie
7. Vykreslenie šípky od symbolickému zapojeniu komponent ku výstupnému prvku - pin alebo ethernet(posledné to uri)
8. Uloženie do výstupného súboru
9. Vykreslenie v prípade gui/výpis potvrdenia úspešného behu v prípade terminálu
