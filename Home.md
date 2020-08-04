Welcome to the peq-expansions wiki!

References
- [FV Project Word Doc](https://docs.google.com/spreadsheets/d/1RaFAVJQY6bo1rRnMeS36npikuO6RtZJfI6SBrqepvgQ/edit?usp=sharing)

query reference for min_expansion lookup
```sql
SELECT s2.spawngroupid, s2.min_expansion, se.chance, n.id, n.name, 
CONCAT('UPDATE spawn2 SET min_expansion = ', s2.min_expansion, ' WHERE spawngroupid = ', s2.spawngroupid, ' -- ', n.name, ' ', se.chance, '% chance') spawn2
FROM spawn2 s2 INNER JOIN spawnentry se ON s2.spawngroupid = se.spawngroupid INNER JOIN npc_types n ON n.id = se.npcid
WHERE n.name = 'Chaenz_Abella'
LIMIT 10
```

### Expansion list

|ID|Name|Year|Level|
|---|---|---|---|
|0|[[Classic]]|1999|50|
|1|[[The Ruins of Kunark]]|2000|60|
|2|[[The Scars of Velious]]|2000|60|
|3|[[The Shadows of Luclin]]|2001|60|
|4|[[The Planes of Power]]|2002|65|
|5|[[The Legacy of Ykesha]]|2003|65|
|6|[[Lost Dungeons of Norrath]]|2003|65|
|7|[[Gates of Discord]]|2004|65|
|8|[[Omens of War]]|2004|70|
|9|[[Dragons of Norrath]]|2005|70|
|10|[[Depths of Darkhollow]]|2005|70|
|11|[[Prophecy of Ro]]|2006|70|
|12|[[The Serpent's Spine]]|2006|75|
|13|[[The Buried Sea]]|2007|75|
|14|[[Secrets of Faydwer]]|2007|80|
|15|[[Seeds of Destruction]]|2008|85|
|16|[[Underfoot]]|2009|85|
|17|[[House of Thule]]|2010|90|
|18|[[Veil of Alaris]]|2011|95|
|19|[[Rain of Fear]]|2012|100|
|20|[[Call of the Forsaken]]|2013|100|
|21|[[The Darkened Sea]]|2014|105|
|22|[[The Broken Mirror]]|2015|105|
|23|[[Empires of Kunark]]|2016|105|
|24|[[Ring of Scale]]|2017|110|
|25|[[The Burning Lands]]|2018|110|

### Halloween
ID|#|Year
--|--|--
9|1st|2005
10|2nd|2006
11|3rd|2007
12|4th|2008
13|5th|2009


### Frostfell
ID|#|Year
--|--|--
|12|1st|2006
|13|2nd|2007
|15|3rd|2008
|16|4th|2009

### Anniversary
ID|Year|#
--|--|--
8|2004|5th
10|2005|6th
12|2006|7th
14|2007|8th
16|2008|9th
17|2009|10th
18|2010|11th
19|2011|12th
20|2012|13th
21|2013|14th
22|2014|15th
23|2015|16th
24|2016|17th
25|2017|18th
26|2018|19th
27|2019|20th
28|2020|21st