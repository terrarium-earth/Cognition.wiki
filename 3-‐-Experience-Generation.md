## Bibliophages

**Bibliophages** are tiny mechanical creatures that digest books, releasing the stored knowledge as XP in the process. Using a bibliophage on a bookshelf will turn it into an infected bookshelf. Infected bookshelves slowly release XP orbs as the bibliophages degrade them, eventually turning into blocks of **Forgotten Dust**. 

[pic of bibliophage]

While infected, bookshelves undergo the following processes:

1. XP production – works similarly to mob spawner mechanics. Bookshelves have a minimum and maximum spawn delay. Upon being placed, the bookshelf generates a random number between the two bounds and waits for that number of ticks, before producing an XP orb. The delay then resets and the process repeats

2. Infection – Infected bookshelves can infect other bookshelves adjacent to (directly touching) them. Every second, a given infected bookshelf has a 2.5% chance to infect one adjacent bookshelf, if there are any present, converting it into another infected bookshelf.

3. Decay – Each infected bookshelf has a set durability. Every second, infected bookshelves have a 75% chance of incrementing their decay value. When the decay value reaches the durability value, the bookshelf decays into a block of forgotten dust.

[pic of bookshelves, infected bookshelves & forgotten dust]

**Other Mechanics**

Apart from vanilla bookshelves, bibliophages can also feed on **enchanted bookshelves** and **archiver's bookshelves**. Enchanted bookshelves produce XP four times as quickly, while archiver's bookshelves last four times as long. 

Infected bookshelves cannot be harvested, even with silk touch. If broken, the bookshelf will drop a random amount of XP proportional to its remaining durability. However, this amount will be far less than its expected lifetime production would otherwise yield. It will also drop 1 forgotten dust.

**Summary of Properties**

![summary of properties](https://i.imgur.com/YkrxCzb.png)