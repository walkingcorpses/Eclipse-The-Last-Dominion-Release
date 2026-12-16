# Development Updates

## 2026-12-17 — Levels, gear, crafting, trade, a companion and a village to rebuild (Milestone 6)

The game now has the systems an RPG lives on, and they all work together in one save.

- **Experience and levels.** You earn experience by defeating enemies, finishing quest steps and finding new places. Each level gives a skill point.
- **A skill web for six disciplines.** Knight, Berserker, Ranger, Mage, Assassin and Paladin each have their own branch, and there is no class to pick: spend points in any branch and mix them. Some skills need skills from other branches. You can reset all your points for free at a rest point.
- **New weapons and armour.** A greatsword, a dagger, a hunting bow that fires arrows and a round shield for the off hand. Armour covers head, chest, hands, legs, feet and cloak, with two ring slots. Each piece adds defence (capped at 60%) and sometimes health, stamina or mana. The journal shows what each piece would change before you put it on.
- **Gathering and crafting.** Mine ore, cut timber and pick emberleaf. Then use the forge, the alchemy table and the workbench to make ingots, swords, bows and healing potions. Smithing, alchemy and woodworking level up as you craft, and a skilled crafter makes fine or masterwork pieces.
- **Trading.** Odo in Cinderwatch now buys and sells. Prices are shown up front and depend on how Cinderwatch sees you: friends pay less, and a hostile town won't trade with you at all. His stock fills back up after you rest.
- **A companion: Ilse.** Return the carter's ring to his widow and she will travel with you. She follows you between regions, fights at your side, and goes back to Cinderwatch when you send her home.
- **Rebuild Thornfield.** Once Thornfield is cleared it becomes your village. Spend gold and materials on a storage shed, a workshop, a farm plot, a goat pen and a palisade, and watch its people, security, supply and morale change. Resting moves the day on: the emberleaf crop ripens, the goats give milk, and building the workshop brings a trader to the village.
- **Tested together.** One automated test plays a game that uses everything at once. It levels up from a quest, places and a fight, learns a skill, forges a sword, sells the spare to Odo, brings Ilse along, builds the farm, rests two nights and harvests. Then it saves, loads and checks that every system came back.

![Thornfield rebuilt](screenshots/2026-12-17-m6-thornfield.png)
*Thornfield with its first new buildings: the storage shed and workshop, with the farm plot on the left.*

![Ilse in Thornfield](screenshots/2026-12-17-m6-ilse.png)
*Ilse travelling with the player in Thornfield.*

![The character page](screenshots/2026-12-17-m6-character.png)
*The journal's character page: level, experience, professions, gear and the skill web.*

![New gear in Cinderwatch](screenshots/2026-12-17-m6-armoury.png)
*New gear laid out in Cinderwatch.*

Still placeholder: buildings, stations and resource nodes are plain shapes, armour doesn't show on the body yet, and the bow and shield have stand-in models.

**Next:** Milestone 7, building out the regions with real art and content.

## 2026-12-16 — A world that changes, a second region and the first boss (Milestone 5)

The world now reacts to the story, you can walk into a second region, and the first dungeon ends with a boss fight.

- **The world follows the story.** Thornfield burns while the Thralls hold it. Clear them and the fires go out, and survivors set up camp among the ruins. Load a save and the village looks the way you left it.
- **A second region: the edge of the Hollow Forest.** A path north out of Thornfield leads into a dark forest of dead trees. You walk through a gate and you are there, with everything you carry. Enemies you defeated stay defeated in both places, and saving and loading works in either region.
- **A tougher kind of Thrall.** The Hollow Thrall Champion guards a clearing in the forest. It is bigger and harder-hitting, and it takes far more to bring down than an ordinary Thrall.
- **The first dungeon: the crypt under the King's Memorial.** A stair beside the old battlefield memorial leads down past two guards to a burial hall.
- **The first boss: the Hollow Warden.** The doors shut behind you and a boss health bar appears. The Warden fights harder twice as its health drops, and its warning glow changes colour each time. If you fall, the fight starts over. Defeat it and a sealed room opens, holding the Warden's Seal.
- **Factions keep score.** Cinderwatch now remembers how you treat its people: giving the carter's ring back to his widow raises your standing there.
- **Tested by bots.** A bot fights the Warden with real key presses. Other tests cross between regions, save and load in each, and check the world comes back the same. A streaming test runs the full length of the King's Road and found no stutter over 50 ms.
- **Fixed:** lights in the earlier maps came out bluer than intended. Fires, torches and the dusk sky now have their proper warm colours.

![Thornfield burning](screenshots/2026-12-16-m5-thornfield-burning.png)
*Thornfield while the Thralls hold it.*

![Thornfield cleared](screenshots/2026-12-16-m5-thornfield-camp.png)
*The same spot after clearing it: the fires are out and survivors have made camp.*

![The edge of the Hollow Forest](screenshots/2026-12-16-m5-hollow-forest.png)
*Arriving at the edge of the Hollow Forest.*

![The Hollow Warden](screenshots/2026-12-16-m5-hollow-warden.png)
*The boss bar as the fight with the Hollow Warden begins.*

![The reward room](screenshots/2026-12-16-m5-reward-room.png)
*The Warden is down and the sealed room is open.*

Still placeholder: the places are grey blocks that show the layout before the real art goes in, and the people are mannequins.

**Next:** playtesting by hand (fight balance and how the boss feels), then the real look of the Ashen Kingdom.

## 2026-12-16 — The first story slice (Milestone 4)

The game now starts like a real game: a title screen, character creation, an opening cinematic, and a short story you can play from start to finish.

- **Title screen and three save slots.** New game, load, settings and quit, all usable with keyboard and mouse or a controller.
- **Character creation.** Name your character and pick body, skin tone, garb, the shape of the Meridian mark on your hand, and voice, or press Randomise.
- **Opening cinematic.** The sun goes black over the old King's Road, a carter shouts to hide the children, and the Hollow Thralls on the road back away from the mark on your hand. Hold Space (A on controller) to skip it, and watch it again any time from the journal.
- **Two quests.** The main quest, *Ash and Embers*, takes you to Cinderwatch, the burnt village of Thornfield and an old battlefield memorial. The side quest, *The Carter's Ring*, starts with Ilse, the carter's widow.
- **Talking to people.** Voiced conversations with choices the story remembers, such as whether you show anyone the mark.
- **Journal:** active quests, codex entries about the people and lore you meet, the cinematics you have seen, and saving.
- **Music and sound.** Original music for the wilds and for Cinderwatch, and sound for the spells.
- **A real Hollow Thrall.** The first enemy is no longer a mannequin: it is a rotting soldier in torn leather, with a bare skull and bony hands. It was modelled, rigged and textured with AI tools that run on our own machine, with new hands fitted and the clothes repainted afterwards.
- **Tested by bots.** Automated bots play the whole slice with real key presses, once in third person and once in first person, from the title screen to the end card, fights and conversations included.

![Character creation](screenshots/2026-12-16-character-creator.png)
*Character creation. The name was typed by the test bot.*

![The opening cinematic](screenshots/2026-12-16-opening-cinematic.png)
*The opening cinematic.*

![The Hollow Thrall up close](screenshots/2026-12-16-hollow-thrall.png)
*The new Hollow Thrall.*

![Thornfield](screenshots/2026-12-16-thornfield.png)
*Thornfield after the fight.*

![The journal](screenshots/2026-12-16-journal.png)
*The journal: quests, codex, cinematics and saving.*

Still placeholder: the player character and the other people are mannequins, the voices are temporary computer voices until we cast actors, and the places are grey blocks that show the layout before the real art goes in.

**Next:** playtesting this slice by hand (how it feels with a controller, the fight balance, the voices), then the real look of the Ashen Kingdom.

## 2026-11-25 — First playable combat (Milestone 3)

The first complete fight is in. You can pick up a weapon, fight an enemy that warns you before it strikes, block, parry, dodge, cast a spell, win or die, and save and load. All of it plays the same in first person and third person.

- **Health, stamina and mana.** Attacks, blocks and dodges cost stamina, spells cost mana, and both refill over time.
- **Pick things up** by looking at them and pressing E (Square on controller). You have to be close: the third-person camera can't grab things your character couldn't reach.
- **Iron Sword:** a three-hit light combo, plus a heavy attack when you hold the button that knocks the enemy off balance.
- **Ember Bolt:** an aimed fire spell that flies to the centre of the screen in both views, with a short cooldown.
- **Defence:** block to take a quarter of the damage, block at the last moment to **parry** (no damage, enemy staggered), or dodge out of the way.
- **The Hollow Thrall,** the first enemy. It chases you, glows red while it winds up an attack so you can react, and can be staggered and killed.
- **Same fight, either view.** An automated test plays the whole fight in third person and again in first person and checks that every number comes out the same.
- **Quick save and load** (F5 / F9, for testing) keep your position, health, equipment and what you've already picked up.
- If you die, you come back at the start with your gear.

![The Hollow Thrall winding up an attack](screenshots/2026-11-25-combat-telegraph.png)
*The Hollow Thrall glows red while winding up its attack: the moment to block, parry or dodge.*

![First person with the Iron Sword](screenshots/2026-11-25-combat-first-person.png)
*First person: the sword in hand and the enemy's health bar after a few hits.*

![Picking up the Iron Sword](screenshots/2026-11-25-pickup-prompt.png)
*Looking at an item shows what you can do with it.*

Everything you see is a temporary placeholder: the box "sword", the mannequin characters, the unarmed punch animations and the simple on-screen bars. Real art, animation and interface come later. This milestone was about making the fight work.

**Next:** the first story slice: character creation, the opening cinematic, a hub in the Ashen Kingdom, and the first main and side quests.

## 2026-11-25 — Player character and dual camera (Milestone 2)

The player can now walk, run, sprint, crouch and jump, and switch between first-person and third-person at any moment.

- **One character, two views.** Switching only changes the camera. Your speed, direction, aim, crouch and jump carry straight through, even mid-air.
- **Smooth switch:** a quarter-second blend, no loading. If a switch can't happen right then (in future, during a cutscene or a climb), it waits and happens as soon as it can, instead of being ignored.
- **First person** uses Unreal Engine 5.8's first-person rendering, so arms and weapons won't clip into walls.
- **Third person** has an over-the-shoulder camera that stays out of walls and ceilings.
- **Controls:** V on keyboard or D-pad Up on controller to switch views, and the bindings can be changed.
- **Ultrawide:** 21:9 screens see more of the world, not less.
- Head bob can be turned down to zero for players sensitive to camera motion.

![Third person](screenshots/2026-11-25-third-person.png)
*Third person in the camera test area. The character is Epic's standard mannequin, a temporary placeholder.*

![First person](screenshots/2026-11-25-first-person.png)
*The same spot in first person.*

![Ultrawide](screenshots/2026-11-25-third-person-ultrawide.png)
*21:9 ultrawide: same vertical framing, wider view.*

**Next:** core gameplay, covering interaction, health and stamina, a first melee and ranged/magic weapon, and a first enemy, all playable in both views.

## 2026-11-25 — Foundation complete (Milestone 1)

The technical foundation is in place:

- The project now runs on its own C++ code (Unreal Engine 5.8).
- **Save system:** versioned saves that also protect against crashes. Every save is checksummed, and if the latest save is damaged, the game falls back to the previous one automatically.
- **Settings:** groundwork for camera and accessibility options, including separate first- and third-person field of view, look sensitivity and inversion, and camera shake and head-bob reduction.
- An automated test suite that checks these systems on every build.
- Modern lighting is switched on (Lumen global illumination and virtual shadow maps).

![First test map — placeholder floor and sky](screenshots/2026-11-25-dev-foundation-map.png)
*First engine test map. Placeholder floor and sky only; used to verify the lighting setup.*

**Next:** the player character and the first-person/third-person camera system. You will be able to switch between the two at any time.

## 2026-11-25 — Project kick-off

- Completed the full design specification and a technical audit of the starting project.
- Locked the engine version: Unreal Engine 5.8.
- Set up source control and the development toolchain.
