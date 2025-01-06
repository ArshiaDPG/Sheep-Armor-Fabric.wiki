# Adding new sheep variants

Adding new sheep variants is similar to the vanilla wolf variants, however there is some extended functionality. We will go over all of it here.

## Where the files go
First you will need to make a file that defines the variant.
The file will go in "data/[MOD_ID]/sheep_variant/[VARIANT_NAME].json".
Some of the parameters that should be included are:

## Texture paths
Much like wolf variants, you define what the sheep variant looks like by including the texture paths.
`"inner_wool_texture": "armored_wool:textures/entity/sheep/barn_inner_fur",
  "texture": "armored_wool:textures/entity/sheep/barn",
  "wool_texture": "armored_wool:textures/entity/sheep/barn_fur"`
texture: Path to the texture of the sheep's body.
wool_texture: Path to the wool texture of the sheep.
inner_wool_texture: This mod adds the ability for sheep to have the bits of wool on their body be colored just like the main wool parts. However if you wish to remove the inner layer regardless of the config you can simply add `"has_inner_wool": false` to the file.
Not including one of the textures will result in the texture using the vanilla sheep texture.

## Wool Colors
Each sheep variant has a weighted list of different colors that it can naturally spawn with.
The format for this list is as seen here:
`"wool_colors": [
    {
      "color": "black",
      "weight": 5
    },
    {
      "color": "gray",
      "weight": 5
    },
    {
      "color": "light_gray",
      "weight": 5
    },
    {
      "color": "brown",
      "weight": 3
    },
    {
      "color": "pink",
      "weight": 1
    },
    {
      "color": "white",
      "weight": 481
    }
  ]`