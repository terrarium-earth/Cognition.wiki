## Bibliophages

**Bibliophages** are tiny mechanical creatures that digest books, releasing the stored knowledge as XP in the process. Using a bibliophage on a bookshelf will turn it into an infected bookshelf. Infected bookshelves slowly release XP orbs as the bibliophages degrade them, eventually turning into blocks of **Forgotten Dust**. 

![bibliophage](https://i.imgur.com/FsNLwee.png)

While infected, bookshelves undergo the following processes:

1. XP production – works similarly to mob spawner mechanics. Bookshelves have a minimum and maximum spawn delay. Upon being placed, the bookshelf generates a random number between the two bounds and waits for that number of ticks, before producing an XP orb. The delay then resets and the process repeats

2. Infection – Infected bookshelves can infect other bookshelves adjacent to (directly touching) them. Every second, a given infected bookshelf has a 2.0% chance to infect one adjacent bookshelf, if there are any present, converting it into another infected bookshelf.

3. Decay – Each infected bookshelf has a set durability. Every time an infected bookshelf produces an XP orb, its decay value is incremented. When its decay value becomes equal to its durability, the bookshelf decays into a block of Forgotten Dust.

![bookshelves](https://i.imgur.com/5p9ViDe.png)

**Other Mechanics**

Apart from vanilla bookshelves, bibliophages can also feed on **enchanted bookshelves** and **archiver's bookshelves**. Enchanted bookshelves produce four times as much XP before decaying. Archiver's bookshelves produce three times as much XP, but at a slower rate. 

Infected bookshelves cannot be harvested, even with silk touch. If broken, the bookshelf will drop a random amount of XP proportional to its remaining durability. However, this amount will be far less than its lifetime production would otherwise yield. It will also drop 1 forgotten dust.

Lastly, infected bookshelves can be disabled and enabled by shift-right-clicking with a Staff of Attunement. Disabled bookshelves will not produce XP, infect adjacent bookshelves, or decay.

## Notice: As of v2.2.2, these properties are no longer up-to-date

**Summary of Properties**

| Block | Orb Value | Avg Spawn Delay | Avg XP/s | Spawns | Avg Lifespan | Total XP generated |
| ----- | --------- | --------------- | -------- | ------ | ------------ | ------------------ |
| Infected Bookshelf | 12 | 120 ticks (6s) | 2 | 100 | 600s (10min) | 1200 (28Lv) |
| Infected Archiver's Bookshelf | 24 | 160 ticks (8s) | 3 | 150 | 1200s (20min) | 3600 (43Lv) |
| Infected Enchanted Bookshelf | 48 | 120 ticks (6s) | 8 | 100 | 600s (10min) | 4800 (48Lv) |

