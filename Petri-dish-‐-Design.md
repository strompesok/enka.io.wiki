# Game Design

In Petri Dish, you first start by making your own creature in the "construction phase". After 2-3 minutes, you then enter the petri dish arena and have to fight in either a 1v1, 2v2, 3v3 or 4v4 format.


## Creature Designer
The creature designer is most importantly _flexible_, allowing pure customization to your hearts content. It is separated into the creatures individual limbs, as you choose the creatures forearm, the upper arm, the head and the mouth, along with other options that unique options that grant custom abilities and stats like;

- Big front legs -> "Stomp" ability
- Big hind legs -> Higher jump ability
- Big mouth -> "Bite" ability
- Venomous pocket -> Ability to shoot venom across large distances

This all works in tandem with a system where each limb grants you one "slot" in a specific category of your stats.
### Slots
You will in total have 6 slots, 6 not being arbitrary, but rather the amount of rounds played in a single game of Petri Dish. A slot can be one of four stat options that your character can have; strength, vitality, speed and magic. Each limb then fills one of these slots, therefore concluding that you can attach a total of 6 limbs to your character.

These slots then have stat bonuses, for example if you had 1 slot in vitality, 2 in strength, 2 in speed and 1 in magic, you would then have 1 constant stat bonus in vitality, the same constant in strength but applied twice and so on.

### "Magic ability"
To top it all off, you can select one magical ability that your creature will have. They all have different cooldowns. These include but are not limited to:
- An AOE healing drop-off ability, leaving a circle of healing for your teammates on the floor, remaining for some seconds before disappearing again
- A spin-attack ability making your creature spin in a circle for a couple seconds hitting everything in its path and dealing small but constant damage.


## Fighting phase
After the creature designing phase is over, everyone is then transported to the petri dish arena, each team on each side, to fight off the opposing team. A countdown will then start when all players are loaded in, counting down from 3. A team wins when they have downed every opposing player.

When a team then wins the fight, it is straight back to the drawing board to redesign your character, but the winning team will have a random limb be "locked", stopping them from changing that limb.

### Comeback mechanics
#### Limb-locking
Upon a team winning a round of the game, each player on the team will have a random limb be locked from change. This is all in a goal to slow down the winning team and give the losing team a better chance at coming back by countering the enemy. All this because, a core design-principle for Enka.io is to keep it fun for everyone; and if the enemy team is bodying the others, it simply isn't a fun experience for the losing team.

#### Conditional events
Conditional events will be triggered for the losing team, if only one player is left. It will be based on how they've designed their creature in terms of stats.
**Example:** If one player is left, fighting three others, and said one player has high speed, then lightning might spawn which leaves "stun-zones" on the floor that hit in a designated amount of seconds. This leaves the enemy players, who might not have as much speed, at a disadvantage.

# What's fun about Petri Dish?
The main appeal of Petri Dish is definitely the team composition element of it. One person chooses a jumping spider like creature to jump into the battlefield leaving healing fields, and then jumps out shooting venom at the enemies. The other chooses a more tanky vitaly-based build with a spin-attack ability. The third chooses all damage and speed, allowing them to quickly poke large amounts of damage at the enemy, but if they're caught off guard they'll quickly lose large margins of their health. It's all supposed to work together to give a unique and fun game of slow-paced creature countering and realtime action in the fighting phase.

# Potential challenges
- Until Petri Dish, no game has been realtime
  - The server might get overloaded faster
  - Probably needs a reformed server-side architecture to account for this
  - This is not so much a downside or a problem at all though, as it was already a plan to even have physics based games on Enka.io, which will most definitely overload the server a lot more, and require a different structure to the backend.
- A skill based game can be infuriating, and not fun for the general audience Enka.io is striving to appeal to
  - This is why we decided to implement the limb-locking mechanic, as to keep it all fun and games. That should lowkey be our slogan.