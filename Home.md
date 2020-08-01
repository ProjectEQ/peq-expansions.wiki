Welcome to the peq-expansions wiki!

References
- [FV Project Word Doc](https://docs.google.com/spreadsheets/d/1RaFAVJQY6bo1rRnMeS36npikuO6RtZJfI6SBrqepvgQ/edit?usp=sharing)

query reference for min_expansion lookup
```sql
SELECT s2.id, s2.min_expansion, se.chance, n.id, n.name, 
CONCAT('UPDATE spawn2 SET min_expansion = ', s2.min_expansion, ' WHERE id = ', s2.id, '; # ', n.name, ' ', se.chance, '% chance') spawn2,
CONCAT('UPDATE npc_types SET min_expansion = ', s2.min_expansion, ' WHERE id = ', n.id, '; # ', n.name, ' ', se.chance, '% chance') npc 
FROM spawn2 s2 INNER JOIN spawnentry se ON s2.id = se.spawngroupid INNER JOIN npc_types n ON n.id = se.npcid 
WHERE n.name = 'Kayci_Strahtin'
LIMIT 5;
```

Expansion list
---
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