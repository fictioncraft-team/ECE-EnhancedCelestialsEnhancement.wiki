You can also configure crop growth based on current lunar event using this mod (Added in 1.0.2)

```javascript
{

  "blood": [

    {

      "name": "minecraft:nether_wart", //The name of the crop block that you want to change, you can check this by placing down the seed and look on the right side in F3.

      "isWhitelist": true //true means only grow during this lunar event, false means the oposite.

    }

  ],

  "harvest": [

    {

      "name": "minecraft:wheat",

      "isWhitelist": true

    }

  ]

}```