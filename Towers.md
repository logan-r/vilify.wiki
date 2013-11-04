Rank 1 Towers:<br>
**[T]** Bullet tower<br>
**[C]** Dust tower<br>
**[A]** Slime tower

Rank 2 Towers:<br>
**[TT]** Higher level bullet tower (needs better name)<br>
**[TC]** Bomb tower<br>
**[TA]** Laser tower<br>
**[CC]** Ice tower<br>
**[CA]** Curse tower<br>
**[AA]** Wormhole tower

### Current Tower Data Format
    upgrade(string) : {
        "name": name(string),
        "image": url(string)
    }

### Bullet tower
**image**: none<br>
**upgrade**: T<br>
Fires bullets and doesn't do much else.

### Dust tower
**image**: none<br>
**upgrade**: C<br>
Emits clouds of dust that do very, very little damage. Cloud slows heroes and invisible heroes become visible while in the dust cloud.

### Slime tower
**image**: none<br>
**upgrade**: A<br>
Slow rate-of-fire but does a lot of damage (at least for a rank 1 tower). The slime is acidic so this tower is especially good against armor.