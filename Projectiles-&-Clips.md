## Projectile

A projectile is a bullet that a gun fires. To add new projectiles to a module you need to add a projectile configuration file to your module's configs.

**A projectile consists of 2 parts**:
* A texture of the projectile in _assets/textures/projectiles/_
* A clip that is actually attached to the gun to fire the projectile.

The **properties** of projectile must be defined in _/configs/projectilesConfig.json_ . These include:
* Damage - _dmg_
* Damage Type - _dmgType_
* Speed of the projectile - _speed_
* Texture - _tex_
* Size of the texture (scale) - _texSz_
* The collision effect settings (the glowing animation for gun fire) _collisionEffect_
    * The effect file - _explFire_
    * Size - _size_
    * Texture for the collision effect - _tex_
    * Tint for the effect - _tint_
* The sound for the firing effect - _collisionSound_

For more properties, see [this schema](https://github.com/MovingBlocks/DestinationSol/blob/develop/engine/src/main/resources/org/destinationsol/assets/schemas/schemaProjectileConfig.json).

An **example** of the config from the caution module:

```json
{
    "rbc": {
        "dmg": 3,
        "dmgType": "energy",
        "speed": 6,
        "tex": "caution:rbc",
        "texSz": 0.15,
        "collisionEffect": {
            "effectFile": "core:explFire",
            "size": 0.1,
            "tex": "core:fire",
            "tint": "220 0 0"
        },
        "collisionSound": "core:blastCollision"
    }
}
```

## Clips

A clip is the ammo used by a gun. Each clip is associated with a projectile.
Clips are stored in the _/items/clips/_ directory.

**A clip consists of 2 parts**:
* A configuration file
* An icon that is displayed in stats when the clip is in use.

The **properties** of a clip must be defined in the configuration file in its own directory. These include:
* The projectile that the clip stores - _projectile_
* The capacity of the clip - _size_
* Price - _price_
* Name of the icon for the clip - _iconName_
* Name displayed in-game - _displayName_
* Plural word for projectiles - _plural_

An **example** of the config from the caution module:

```json
{
    "projectile": "rbc",
    "size": 30,
    "price": 20,
    "iconName": "rbcClip",
    "displayName": "Red Blood Cell",
    "plural": "cells"
}

```