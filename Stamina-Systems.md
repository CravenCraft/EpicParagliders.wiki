In my _opinion_(strong emphasis here), there are **three** main ways to play this mod, and I'll list them out below.

However, I have mod this mod _**highly**_ configurable. So, if a skill or weapon drains too much stamina for your liking, then there is likely a server config option to change that to your heart's content so that you can play it the way _**you**_ want.

# The Three Main Stamina Systems

## Default
**Easiest** - No stamina drain when running or swimming.

This is the default out of the box system for this mod. If you install this mod (along with Epic Fight and Paragliders), and just play Minecraft without modifying any of the configs, then you will be playing this way.

* Running & Swimming Consumes Stamina: **No**
* Attacks & Skills Consume Stamina: **Yes**

Using this system you will only worry about stamina inside of an actual fight, and won't be hindered by it when exploring the world. If you want a more realistic combat experience, but want to keep world exploration more like vanilla Minecraft, then use this.

## Elden Ring-like
**Medium** - Stamina drain when running & swimming in combat.

This is a nice middle ground between the default option and the full Dark Souls-like RPG system. If you go into the `serverconfig` folder, which is located here: `saves/<YOUR_WORLD_NAME>/serverconfig/`, after loading into your world at least once after the mod is installed, then you will find both a `paraglider-server.toml` and `epicparagliders-server.toml` config file. 

* In the `paraglider-server.toml` set the `runningAndSwimmingConsumesStamina` to equal `true`
* In the `epicparagliders-server.toml` set the `elden_ring_stamina_system` to equal `true`

With these options enabled, players will only consume stamina from running when in **battle mode**, and for about 3 seconds after exiting battle mode. When the player is in **mining mode** they will not consume any stamina (unless just exiting combat mode). This is a good middle ground to ensure that when in combat running or swimming from enemies will not be as viable as in vanilla.