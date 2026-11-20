- Opposing trains on **single track without passing loops** can't pass each other. They stop safely apart and wait.
- Activator rails do nothing, and comparators read 0 from trains on detector rails.
- Only **plain rails** can be junctions.
- **Route finding** only sees loaded chunks, up to 4,096 rail blocks. Beyond that it heads in the straight-line
  direction of the destination.
- On curves the **coupling link** is drawn straight ahead from the coach, so it may not meet the car in front exactly.
- The station sign countdown is an estimate. It is corrected every second, but a train held up by other trains or
  signals arrives later than first shown.
- There is **one kind of locomotive and one kind of coach** ([add-ons](Add-ons) can add other cars). Locomotives can
  be painted; coaches can't.
- Web map icons are the same for every train: they don't show its paint colour.
- Diorama only shows trains your game has loaded, and doesn't mark stations.
- Fabric edition: dedicated servers **pause when empty** unless `pause-when-empty-seconds=0`.
- **Not included by design:** freight, item or fluid transport, inventories, logistics. [Add-ons](Add-ons) can add
  them.

---

← [Numbers at a Glance](Numbers-at-a-Glance) · [Home](Home) · [Reporting Bugs](Reporting-Bugs) →
