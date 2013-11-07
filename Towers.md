Rank 1 Towers:<br>
**[T]** Machine gun tower<br>
**[C]** Dust tower<br>
**[A]** Slime tower

Rank 2 Towers:<br>
**[TT]** Gatling tower<br>
**[TC]** Bomb tower<br>
**[TA]** Laser tower<br>
**[CC]** Ice tower<br>
**[CA]** Curse tower<br>
**[AA]** Wormhole tower

Rank 3 Towers:<br>
**[TTT]** Lightning tower<br>
**[TTC]** Missile tower<br>
**[TTA]**<br>
**[TCC]** Plasma tower<br>
**[TCA]** Death ray tower<br>
**[TAA]**<br>
**[CCC]** Radiation tower<br>
**[CCA]** Antimatter tower<br>
**[CAA]** Hypnosis tower<br>
**[AAA]** Void tower

***

### Current Tower Data Format
    upgrade(string) : {
        "name": name(string),
        "image": url(string)
    }

***

### Bullet tower
**image**: [rough sketch](https://f.cloud.github.com/assets/3229837/1478057/32679972-4666-11e3-951e-966b3b696bb0.jpg)<br>
**upgrade**: T<br>
Fires bullets and doesn't do much else.

### Dust tower
**image**: none<br>
**upgrade**: C<br>
Emits clouds of dust that do very, very little damage. Cloud slows heroes and invisible heroes become visible while in the dust cloud.

### Slime tower
**image**: [prototype 1st draft](https://f.cloud.github.com/assets/3229837/1487685/86631fba-4738-11e3-833d-2874e91f3ca4.png)<br>
**upgrade**: A<br>
Slow rate-of-fire but does a lot of damage (at least for a rank 1 tower). The slime is acidic so this tower is especially good against armor.

### Higher level bullet tower (needs better name)
**image**: none<br>
**upgrade**: TT<br>
Fires bullets and doesn't do much else.

### Bomb tower
**image**: [rough sketch](https://f.cloud.github.com/assets/3229837/1478057/32679972-4666-11e3-951e-966b3b696bb0.jpg)<br>
**upgrade**: TC<br>
Drops bombs that do high damage over a big area but the tower's rate-of-fire is very slow.

### Laser tower
**image**: [prototype 1st draft - 1st option](https://f.cloud.github.com/assets/3229837/1487327/2928e006-4732-11e3-9e69-5003b2d3e037.png) or [prototype 1st draft - 2nd option](https://f.cloud.github.com/assets/5432424/1489011/89eaa3d8-4760-11e3-965e-ba73fa6bbfd7.png)<br>
**upgrade**: TA<br>
Low-ish damage, but an ultra fast rate-of-fire and can easily burn through armor.

### Ice tower
**image**: [rough sketch](https://f.cloud.github.com/assets/3229837/1478057/32679972-4666-11e3-951e-966b3b696bb0.jpg)<br>
**upgrade**: CC<br>
Freezes heroes. While frozen heroes can't move but take only a small portion of the damage they would normally take.

### Curse tower
**image**: [rough sketch](https://f.cloud.github.com/assets/3229837/1478057/32679972-4666-11e3-951e-966b3b696bb0.jpg)<br>
**upgrade**: CA<br>
TODO

### Wormhole tower
**image**: none<br>
**upgrade**: AA<br>
Does little (or no) damage but teleports heroes back towards start.

### Lightning tower
**image**: none<br>
**upgrade**: TTT<br>
Fast rate of fire and can chain attack enemies. Also, does extra damage to flying heroes.

### Missile tower
**image**: none<br>
**upgrade**: TTC<br>
Shoots missiles that exploded upon impact with heroes dealing high damage over a large area.

### Death ray tower
**image**: none<br>
**upgrade**: TCA<br>
Shoots a single beam which deals MASSIVE damage, slow rate of fire.

### Radiation tower
**image**: [prototype 1st draft](https://f.cloud.github.com/assets/5432424/1479970/89da9aac-4697-11e3-8a63-e017185de449.png)<br>
**upgrade**: CCC<br>
Create a radiation cloud that deals high damage and also some effect (to be determined).

### Hypnosis tower
**image**: none<br>
**level**: CAA<br>
A stronger version of the ice tower, hypnotised heroes take normal damage.