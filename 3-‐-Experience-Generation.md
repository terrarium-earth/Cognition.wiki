## Bibliophages

**Bibliophages** are tiny mechanical creatures that digest books, releasing the stored knowledge as XP in the process. Using a bibliophage on a bookshelf will turn it into an infected bookshelf. Infected bookshelves slowly release XP orbs as the bibliophages degrade them, eventually turning into blocks of **Forgotten Dust**. 

![bibliophage](https://i.imgur.com/FsNLwee.png)

While infected, bookshelves undergo the following processes:

1. XP production – works similarly to mob spawner mechanics. Bookshelves have a minimum and maximum spawn delay. Upon being placed, the bookshelf generates a random number between the two bounds and waits for that number of ticks, before producing an XP orb. The delay then resets and the process repeats

2. Infection – Infected bookshelves can infect other bookshelves adjacent to (directly touching) them. Every second, a given infected bookshelf has a 2.0% chance to infect one adjacent bookshelf, if there are any present, converting it into another infected bookshelf.

3. Decay – Each infected bookshelf has a set durability. Every time an infected bookshelf produces an XP orb, its decay value is incremented. When its decay value becomes equal to its durability, the bookshelf decays. Prior to update v2.2.3, infected bookshelves decayed into Forgotten Dust blocks. From update v2.2.3 onwards, infected bookshelves will drop 4x Forgotten Dust upon decaying.

**Other Mechanics**

Apart from vanilla bookshelves, bibliophages can also feed on **archiver's bookshelves** and **enchanted bookshelves**. Archiver's bookshelves take twice as long to decay as ordinary bookshelves. Enchanted bookshelves take twice as long to decay as well, and produce orbs that are twice the value. 

While vanilla bookshelves give enchantment tables 1.0 power, Archiver's bookshelves give them 1.5 power, while Enchanted bookshelves give them 2 power.

Infected bookshelves cannot be harvested, even with silk touch. If broken, the bookshelf will drop a random amount of XP proportional to its remaining durability. However, this amount will be far less than its lifetime production would otherwise yield. It will also drop 1 forgotten dust.

Lastly, infected bookshelves can have their redstone sensitivity toggled by shift-right-clicking with a Staff of Attunement. Disabled bookshelves will not produce XP, infect adjacent bookshelves, or decay. The status of a bookshelf and its remaining lifetime can be queried by right-clicking with the staff.

![bookshelves](https://github.com/user-attachments/assets/cfb50b2a-3078-42a8-88ac-ff38562024bf)

*Vanilla, Archiver's and Enchanted bookshelves (top), their infected counterparts (bottom), and Forgotten Dust*

**Summary of Properties**

| Block | Orb Value | Spawns | Total XP generated | Avg Spawn Delay | Avg XP per second | Avg Lifespan |
| ----- | --------- | --------------- | -------- | ------ | ------------ | ------------------ |
| Infected Bookshelf | 6 | 100 | 600 (20Lv) | 200 ticks (10s) | 0.6 | 1000s (17min) |
| Infected Archiver's Bookshelf | 6 | 200 | 1200 (28Lv) | 200 ticks (10s) | 0.6 | 2000s (33min) |
| Infected Enchanted Bookshelf | 12 | 200 | 2400 (37Lv) | 200 ticks (10s) | 1.2 | 2000s (33min) |

## Agar Blocks

Agar blocks serve as a permanent source of Bibliophages, removing the need to craft them continuously if your bookshelf supply is inconsistent. Apart from that, when placed next to Infected Bookshelves, Agar blocks may also exert special effects on the bookshelves directly adjacent to them. 

⚠️ These changes will be live from v2.3.1 onwards.
- **Nutrient Agar** — Every second, has a 0.5% chance to infect one adjacent bookshelf. 
- **Insightful Agar** — Reduces the spawn delay of adjacent bookshelves by 25%. Every second, has a 1% chance to infect one adjacent bookshelf. 
- **Extravagant Agar** — Increases the orb value of adjacent bookshelves by 25%. Every second, has a 2% chance to infect one adjacent bookshelf. 

The effects of Insightful Agar and Extravagant Agar blocks do not stack with blocks of the same type. For example, if a bookshelf is placed between two Insightful Agar blocks, the spawn delay reduction will remain at 25%. However, Insightful and Extravagant agar blocks may stack with one another. For example, if a bookshelf is placed between an Insightful Agar block and an Extravagant Agar block, it will receive both the spawn delay reduction of 25% and the 25% orb value boost. 