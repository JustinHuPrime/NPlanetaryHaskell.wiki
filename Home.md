NPlanetary is a game of interplanetary logistics and tactics, where up to four players compete and try to conquer a two-dimensional recreation of the solar system. Inspired by Triplanetary, NPlanetary also features a Newtonian movement system and instead of hexagonal grid cells, space in NPlanetary is continuous. Players purchase civilian ships, like transports and liners, to engage in industry and commerce, converting that economic productivity into warships to go forth and fight other factions, building a strong support network of bases and logistics tankers along the way.

# Taking a Turn

Every player takes their turn at the same time. At the start of a turn, ships recover health, and then players can issue orders to their ships (a ship can get multiple orders).

These orders then get resolved (if a ship gets multiple orders, the orders are resolved in the order sent by the player - it's also irrelevant which ship's orders are resolved first: ordering between ships has no effect.), the physics simulation advances by a turn, and ship crashes and ordnance impacts are resolved.

## Movement

A ship may be ordered to burn some amount in some direction. This burn happens instantaneously, but a ship may only apply one unit per turn of thrust every turn. Regardless of how much thrust is applied, a corresponding amount of fuel is burned from the ship's fuel supply. Ships out of fuel, of course, cannot thrust, but will continue to coast along their previous trajectory.

As an exception, a warship (see below) has a reserve pool of one unit per turn of thrust they can choose to apply above and beyond the regular one unit per turn limit (although they must still expend fuel for this thrust). Warships regain this reserve pool immediately when they dock at an orbital or asteroid base, or when they land at a planetary base.

Ships are affected by gravity (asteroids have no gravity), but are also susceptible to crashes. A ship that crashes is removed from the game with no affect on the impacted body. Ships, however, cannot crash into each other or ram each other. Additionally, ships moving faster than one unit per turn through an asteroid cluster take damage proportional to the square of their speed for each cluster they pass through.

If a ship is close to an asteroid or orbital base and moving at one unit per turn or less, they can spend enough fuel to bring them to a halt and dock with the base. (See Bases, below, for more information). Likewise, if a ship is close to a planetary base and moving at one unit per turn or less, they can spend enough fuel to bring them to a halt and land at the planetary base.

Ships that are docked at an asteroid or orbital base may also undock, and likewise, ships landed at a planetary base may take off. Ships that undock from an asteroid or orbital base are stationary relative to the base (so a ship that undocks from an orbital base remains in the same orbit as the orbital base). Ships that launch from a planetary base are launched so that they are stationary and one unit away from the centre of the planet they launched from, above the base they launched from. Launching a ship takes no fuel - you can't be landed at a hostile base, and friendly and neutral bases supply the force necessary to launch a ship.

Ships can only be ordered to burn, dock, undock, land, or launch once per turn. (So you can't order your ship to dock and undock in the same turn, nor can your order your ship to burn and dock in the same turn.)

## Combat

A ship whose combat strength isn't defensive can be ordered to attack another ship, an orbital base, or a nuke. Conceptually, this represents the ship using its guns to attack. Ships can be ordered to attack more than one target per turn, but when they do so, they always split their combat strength among their opponents. For each combat, the combat strengths contributed by the attacking ships are summed up and compared to the defending ship's combat strength, and the number of hits dealt is rolled for. Combat strength contributed to an attack is reduced with range according to the inverse-square law: at one unit of range, combat strength is reduced by one, but at two units of range, combat strength is reduced by four. Combat strength contributed to an attack is also modified by relative velocity. If the attacker is moving towards the defender at one unit per turn, the combat strength contributed increases by one, but if the attacker is moving towards the defender at two units per turn, the combat strength contributed increases by four. Likewise, if the attacker is moving away from the defender at one unit per turn, combat strength contributed decreases by one, and if the attacker is moving away at two units per turn, combat strength contributed decreases by four. Motion left or right relative to the defender has no impact on combat strength against that defender.

### Ordnance

Ships may be ordered to drop ordnance. Ordnance doesn't detonate on the turn it was dropped, so as to avoid detonating against the launching ship. There are three kinds of ordnance: mines, torpedoes, and nukes. Only one piece of ordnance may be dropped per turn, and launching ordnance prohibits any logistics action from taking place, nor may the ship be docked or landed at a base. Ordnance will detonate within a certain range of celestial bodies (but not asteroids), bases, ships, and other pieces of ordnance. All ordnance will run for five turns before self-destructing harmlessly and removing themselves from the board. This self destruct happens at the very end of it's fifth turn.

#### Mines

When launched, a mine has the same velocity as the ship it was launched from. A mine affects every ship, orbital base (but not asteroid base) and every other piece of ordnance in its blast radius. Ships and orbital bases take some damage, and other pieces of ordnance are automatically destroyed. Any ship can launch a mine.

#### Torpedoes

When launched, a torpedo has the same velocity as the launching ship, plus up to two units per turn of additional velocity. A torpedo will attempt to detonate against ships, orbital bases, and ordnance. When an object enters the torpedo's attack radius, it will attempt to hit the object, and if it does so, the torpedo detonates, doing damage to ships and orbital bases and removing ordnance. If it misses, it ignores that object until it leaves the torpedo's attack radius and tries to attack another object within its attack radius. Only warships can launch torpedoes.

#### Nukes

Nukes behave the same as mines, except that it will detonate against ships, other ordnance, asteroid clusters, and any base. When it detonates, it automatically destroys ships, other ordnance, asteroid clusters, and bases within a certain radius (but not through celestial bodies). Any ship can launch a nuke, but civilian ships may not have more than one in their cargo hold at a time. Nukes may be attacked, and have a combat strength of two, defensive only, and are destroyed upon having taken any damage at all.

## Logistics

Ships sufficiently close to each other and with a sufficiently small relative velocity may exchange cargo and fuel. Any ship may transfer any amount of fuel or cargo from a disabled ship, and a player's ship can transfer any amount of fuel or cargo from a ship owned by the same player.

Additionally, disabled ships can have fuel and cargo freely taken from them, and can also be captured. When a ship is captured, its weapons are completely destroyed, but is otherwise left in the same condition it was before. Captured ships have their ownership transferred.

Finally, a player can choose to discard some of their ship's cargo, or discard some of their ship's fuel, or decommission their ship while docked or landed.

## Summary

Order           | Description
----------------|------------
Burn            | Changes the ship's velocity by up to one unit per turn
Overload Burn   | Changes the ship's velocity by up to two units per turn. Uses overload burn capacity as well as fuel.
Dock            | Dock at an orbital base or an asteroid base
Undock          | Undock from the same
Land            | Land at a planetary base
Launch          | Launch from a planetary base (takes no fuel)
Attack          | Attack another ship, an orbital base, or a nuke
Launch Ordnance | Launch a mine, nuke, or torpedo - may not happen at the same time as a logistics order
Transfer        | Transfer fuel or cargo - considered a logistics order
Capture         | Captures a disabled ship - considered a logistics order
Discard Cargo   | While at a base, destroy some cargo
Discard Fuel    | While at a base, remove some fuel
Decommission    | While at a base, remove your ship from the game


# Units

Units in the game are split into two categories - civilian ships, like transports, and warships, like corvettes.

There are nine different ships in the game.

Ship Type  | Combat Strength | Fuel Capacity | Cargo Capacity | Cost (MCr)
-----------|-----------------|---------------|----------------|-----------
Transport  | 1 (defensive)   | 10            | 50             | 10
Packet     | 2               | 10            | 50             | 20
Tanker     | 1 (defensive)   | 50            | 0              | 10
Liner      | 2 (defensive)   | 10            | 0              | 50
Corvette   | 2               | 20            | 5              | 40
Destroyer  | 4               | 20            | 10             | 80
Cruiser    | 8               | 20            | 40             | 150
Battleship | 15              | 15            | 50             | 600
Torchship  | 8               | infinite      | 10             | 400

Transports, packets, tankers, and liners are civilian ships, while corvettes, destroyers, cruisers, battleships, and torchships are considered warships.

# Bases

# Prospecting