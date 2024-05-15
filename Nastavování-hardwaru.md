Pro začáteční funkce postačí Arduino UNO deska s LCD 16x2 shieldem, či připojeným displejem.

Pro pokročilejší zážitek doporučuji desku Arduino MEGA s tímto shieldem, ale připojte následujícím způsobem nepájivé pole s joystickem:
* A8 - Y osa joysticku
* A9 - X osa joysticku
* 5V a GND - 5V a GND na joystiku a napájení RG diody
* A10 - tlačítko joystiku
* A11 - zapojte k 5V výstupu z arduina
* 20 - připojte jako anodu k zelené diodě
* 21 - připojte jako anodu k červené diodě
* Na nepájivém poli ještě připojte GND arduina ke katodě LED diody (doporučuji dvoubarevnou, RG diodu)