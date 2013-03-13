### Tower Ideas
* Basic Tower
* Laser Tower
* Freeze Tower
* Dust Tower
* Flame Tower
* Posion Tower
* Lightning Tower
* Cursed Tower


***


### Tower Stats
* Damage (will be effected by heroes resistance, randomness, etc.)
* Range
* Rate of Fire
* Materials (what and how much)
* Special Effects
* **If you can think of other stats, add them.**


***


### Current Tower Data Format
    name(string) : {
        "damage": damage(int),
        "range": range(int),
        "rate": rate(float),
        "materials": {
            "stuffs": amount(int),
            "other stuffs": amount(int)
        }
        "effects": {
            "name of effect": value(int),
            "another effect": value(int)
        }
    }