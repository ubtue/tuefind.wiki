<b>Achtung: das Wiki ist im Entstehungsprozess, die Infos sind noch nicht vollständig und die Links teilweise falsch</b>
## Rechtsquellen 
Im Kirchenrecht gibt es drei Rechtsquellen, deren Paragraphen als Werktitel in der GND normiert sind:

1. Codex Iuris Canonici (CIC) 1917 <br>
   = Gesetzbuch der römisch-katholischen Kirche, Fassung von 1917
1. Codex Iuris Canonici (CIC) 1983 <br>
   = Gesetzbuch der römisch-katholischen Kirche, Fassung von 1983
1. Codex Canonum Ecclesiarum Orientalium (CCEO) <br>
   = Gesetzbuch der katholischen Ostkirchen

Einführende Informationen:
1. CIC > https://de.wikipedia.org/wiki/Codex_Iuris_Canonici
1. CCEO > https://de.wikipedia.org/wiki/Codex_Canonum_Ecclesiarum_Orientalium

***

## Werktitel in der Gemeinsamen Normdatei (GND)

Normiert sind folgende Varianten:
1. Codex als Ganzes
1. Teile eines Codex
1. Einzelne Paragraphen eines Codex
1. Teile von einzelnen Paragraphen

### Codex als Ganzes
1. CIC 1917 (Info in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=1/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2078&SRT=RLV&TRM=CIC+1917&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex Iuris Canonici$f1917 <br>

2. CIC 1983 (Info in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=4/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2078&SRT=RLV&TRM=CIC+1983&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex Iuris Canonici$f1983 <br>

3. CCEO (Info in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=7/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2078&SRT=RLV&TRM=Cceo&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex canonum ecclesiarum orientalium <br>

Zusammenfassung:
- die Codices des CIC und der Codex CCEO werden durch ihren Namen in $t erkannt
- die beiden Varianten des CIC werden durch die Jahresangabe in $f unterschieden (1917 / 1983)

***


### Teile eines Codex
1. CIC 1917 (Beispiel §§1-86 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=8/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1155940490&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex iuris canonici$f1917$p1-86 <br>
410 2 $aKatholische Kirche$tCodex iuris canonici$f1917$pLiber 1 <br>
410 2 $aKatholische Kirche$tCodex iuris canonici$f1917$pBuch 1 <br>

**Bemerkung 1**: die verbalen Umschreibungen (Verweisungsformen) im Marcfeld 410 $p entsprechen den Perikopentitel in der Bibelstellensuche. Sie sind momentan nicht einheitlich vorhanden, wir sollten das aber mitbedenken. D.h. wenn einer als Suche eingibt "CIC17 Liber 1" dann wird die Suche "CIC17 1-86" ausgeführt.

2. CIC 1983 (Beispiel §§1-1551 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=9/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=4689943-1&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex iuris canonici$f1983$p1-1551 <br>

3. CCEO (Beispiel §§1-322 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=10/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=4391445-7&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
130 0$aCodex canonum ecclesiarum orientalium$p1-322 <br>
**Achtung: Bemerkung 2**: im Unterschied zu CIC sind im CCEO die benötigten Daten momentan im Marcfeld 130 und der Name in $a. Wir klären gerade ab, ob das vereinheitlicht werden kann, so dass parallel zu CIC die benötigten Daten im Marcfeld 110 sind und der Name im Unterfeld $t. Das gilt für alle weiteren unten aufgeführten Varianten des CCEO.
Für die Entwicklung der Codex-Suche kann von dieser Vereinheitlichung ausgegangen werden.

Zusammenfassung:
- alle drei Codices werden durch ihren Namen in $t erkannt
- die beiden Varianten des CIC werden durch die Jahresangabe in $f unterschieden (1917 / 1983)
- die Bereiche der gezählten Paragraphen stehen in $p

***

### Einzelne Paragraphen eines Codex
1. CIC 1917 (Beispiel §214 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=4/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1155800230&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex iuris canonici$f1917$p214 <br>

2. CIC 1983 (Beispiel §951 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=3/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1126756393&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex iuris canonici$f1983$p951 <br>

3. CCEO (Beispiel §157 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=11/TTL=1//CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1137334738&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50&COOKIE=U998,Pbszgast,I17,B0728+,SY,NRecherche-DB,D2.104,Eece8db36-0,A,H,R193.197.31.15,FY))

Marc Struktur: <br>
130 0$aCodex canonum ecclesiarum orientalium$p157<br>

Zusammenfassung:
- alle drei Codices werden durch ihren Namen in $t erkannt
- die beiden Varianten des CIC werden durch die Jahresangabe in $f unterschieden (1917 / 1983)
- die einzelnen Paragraphen stehen in $p


***
### Teile eines Paragraphen
1. CIC 1917 (kein Beispiel vorhanden)

2. CIC 1983 <br>
- Beispiel §401,2 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=5/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1155969332&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
110 2 $aKatholische Kirche$tCodex iuris canonici$f1983$p401,2 <br>

- Beispiel §790, 1-2 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=11/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1126753122&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50)
110 2 $aKatholische Kirche$tCodex iuris canonici$f1983$p790,1-2 <br>

- Beispiel §1184,1,3 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=12/TTL=1//CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1126454435&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50&COOKIE=U998,Pbszgast,I17,B0728+,SY,NRecherche-DB,D2.104,Eece8db36-0,A,H,R193.197.31.15,FY) RDA Satz!
110 2 $aKatholische Kirche$tCodex iuris canonici$f1983$p1184$n1,3 <br>
**Achtung: Bemerkung 3:** die Unterteile stehen in einem RDA Satz in $n. Wirklären ab, ob das die neue gültige Variante ist - und wenn ja - bereinigen wir die nicht RDA gerechten Sätze.

- Beispiel §1044,2,2 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=1/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1155800265&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50)
110 2 $aKatholische Kirche$tCodex iuris canonici$f1983$p1044,2,2 <br>

3. CCEO (Beispiel §1087,2 in der [OGND](http://swb.bsz-bw.de/DB=2.104/SET=1/TTL=1/CMD?retrace=0&trm_old=&ACT=SRCHA&IKT=2999&SRT=RLV&TRM=1137243856&MATCFILTER=N&MATCSET=N&NOABS=Y&SHRTST=50))

Marc Struktur: <br>
130 0$aCodex canonum ecclesiarum orientalium$p1087,2 <br>

Zusammenfassung:
- die Teile eines Paragraphen werden mit KOMMATA abgetrennt
- es können Bereiche der Teile vorkommen, erkennbar an -
- es können einzelne Unterteile vorkommen, erkennbar an der Abtrennung mit .