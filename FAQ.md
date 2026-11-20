**Does it change vanilla minecarts or rails?**
No. Minecarts work exactly as before. Tiny Trains only reads the rails, and automatic trains flip plain junction
rails the same way redstone would.

**Which rails can trains use?**
Any vanilla rail block: plain, powered, detector and activator rails, on flats, slopes and curves.

**Do trains hurt players or mobs on the track?**
No. Trains pass through players and mobs without pushing or hurting them, and they don't scoop mobs up like
minecarts do.

**Do detector rails detect trains?**
Yes. A train powers a detector rail while it's over it, exactly like a minecart. See [Detector rails](Signals#detector-rails).

**Can I stop trains from loading chunks?**
Yes, per train: switch **Chunk loading** off in the train screen. Operators can see every train's setting, and stop
trains, with [`/tinytrains`](Commands).

**How long can a train be?**
One locomotive and up to 8 coaches: 19.75 blocks long.

**How many trains can I run?**
As many as you like. Each moving train keeps 50 to 75 chunks loaded (far fewer than a player), so a handful of
trains is cheap, but hundreds of trains spread over a large map will cost server performance.

**Can coaches form a train without a locomotive?**
No. Every train is led by exactly one locomotive. A train can travel coaches-first, though, after reversing.

**Can I push coaches with the locomotive?**
Yes, by reversing: the train runs coaches-first and everything still works, including automatic mode.

**Can trains go to the Nether or the End?**
Trains work in any dimension, but cars can't use portals. Build a separate line in each dimension.

**Will my trains survive a server restart?**
Yes. A running train carries on after a restart, even with no players nearby. Parked trains stay parked.

**Is there a config file?**
Just one, for servers: `config/tinytrains.properties` can switch [chunk loading](Chunk-Loading) off for every
train. Everything else is set per train (train screen) and per station (station screen).

**Can I play in my own language?**
Yes, and you can add one. See [Translations](Translations).

**Can trains carry items?**
Not with Tiny Trains alone: it's passenger only. [Add-ons](Add-ons) can add their own cars, like the freight cars of
Tiny Trains: Expansion.

**Can I name my train?**
Yes, in the train screen. The name appears as a name tag over the locomotive when you look at it.

**Is it safe to use with other mods?**
It uses vanilla rails and standard Fabric or NeoForge APIs and doesn't change vanilla behaviour, so it should get along with most
mods. It hasn't been tested with any particular mod pack.

---

← [Troubleshooting](Troubleshooting) · [Home](Home) · [Messages](Messages) →
