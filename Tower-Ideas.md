### Tower Ideas
* Laser Tower (shoots laser beams)
* Freeze Ray Tower (shoots freeze rays)
* Force Field Tower (Generates a circular force field around it that heroes move slower through)
* **Need much more!**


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
            "name of effect": value(int), // If it's a "slow", then how much would it slow the heroes down?
            "another effect": value(int)
        }
    }