# Wat is concurrency?
Concurrency, in de strictste definitie van het woord, betekent "gelijktijdigheid". Het is een verschil ten opzichte van sequentiality, wat "achtereenvolgend" betekent. 

Programma's die sequential zijn, voeren instructies stap-voor-stap uit. Code die je schrijft wordt van begin tot eind gelezen en uitgevoerd, en instructies wachten op elkaar. 

Lijst van belangrijke termen:
**Programma:** Een uitvoerbare reeks instructies die de processor moet uitvoeren, opgeslagen als bestand op een schijf.
**Process:** Een programma dat uitgevoerd wordt. Het zijn de instructies die een programma bevat maar dan gecombineerd met de middelen die het nodig heeft om te werken, zoals:
* Processorregisters: intern geheugen dat gebruikt wordt in processors om waarden op te slaan waar de processor direct toegang toe moet hebben om zijn werk te kunnen voltooien.
* Program counters: een processorregister dat aangeeft waar een computer zich in zijn programmavolgorde bevindt.
* Stack: Een plekje in het RAM-geheugen waar de interne operaties van een proces, zoals functies, return addressed, parameters bijgehouden worden
* Stack pointers: een processregister dat bijhoudt wat de plek is van het laatste item wat toegevoegd is aan de stack
* Memory pages: Stukken geheugen toegewezen aan het proces
