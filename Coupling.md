Trains are built by chaining coaches onto the back of a locomotive.

## To couple

1. Hold a **chain** (iron or copper on Fabric, iron on NeoForge).
2. Right-click the **free coach**, then right-click the **last car of the train** (the locomotive itself if it has no
   coaches yet). The order doesn't matter: train car first, then coach, works too.
3. The coach snaps into place exactly behind the train and one chain is used up (survival).

After the first click you'll see *"Passenger Coach selected. Now click the car to couple it to."* The selection
belongs to you alone, and the second car must be within 6 blocks of the first.

**Rules:**

- A train always has exactly one locomotive, at the front. Coaches can't form a train on their own.
- You can only add coaches to the **end** of a train.
- The train must be **standing still**.
- The coach must stand on the **same track, right behind** the train (within about 2.5 blocks of where it will end
  up). This stops a coach on a parallel track from being coupled by accident.
- At most **8 coaches** per locomotive.

## To uncouple

Right-click with **shears**:

- on a **coach**: that coach and every coach behind it are uncoupled;
- on the **locomotive**: all of its coaches are uncoupled.

Uncoupled coaches stay standing on the track, and you get one iron chain back per broken coupling.

When coaches are coupled you can see a small chain link between them:

<img src="https://raw.githubusercontent.com/wiki/pvvlvz/TinyTrains-Issue-Tracker/images/coupling-link.png" width="560" alt="Close-up of the coupling link between a coach and the locomotive">

## Coupling messages

| Message | Meaning and fix |
|---|---|
| *Coupled!* | It worked. |
| *Coaches can only couple onto a train with a locomotive.* | Neither car belongs to a locomotive's train. Couple the coach to a locomotive (or a coach already behind one). |
| *Both cars are already coupled. Use shears to uncouple first.* | Both cars already belong to trains, or the coach is still listed as part of another train. Shear it free first. |
| *Couple onto the last car of the train.* | You clicked a car in the middle of a train. Click its last car instead. |
| *The coach must stand on the same track, right behind the train.* | Move the coach onto the track right behind the last car, or check that the track behind the train is long enough and connected. |
| *Stop the train before coupling.* | The train is moving. Stop it first. |
| *This train already has the most coaches a locomotive can pull.* | 8 coaches is the maximum. |
| *This car isn't coupled to anything.* | You used shears on a car that isn't part of a train with coaches. |
| *Uncoupled.* | Shears worked. |

---

← [Riding](Riding) · [Home](Home) · [Driving](Driving) →
