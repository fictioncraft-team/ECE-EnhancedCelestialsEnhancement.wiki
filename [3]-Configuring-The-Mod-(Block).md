You can also configure block drop based on current lunar event using this mod (Added in 1.1.0)

```javascript
{
  "blood": [
    {
      "name": "minecraft:stone", //block registry name
      "isWhitelist": true, //true means only modify drop during lunar event, false means oposite
      "drops": [
        {
          "name": "minecraft:iron_ingot", //item registry name
          "minAmount": 1, //minimum of items to drop
          "maxAmount": 2, //maximum of items to drop
          "chance": 40 //chance of dropping
        }
      ]
    }
  ],
  "harvest": []
}```

