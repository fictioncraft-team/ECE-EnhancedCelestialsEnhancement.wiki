Now you can start configuring the json config.

```javascript
{
 //this array is for modification that happens in bloodmoon

  "blood": [

    {

      "name": "minecraft:cow",

      //On this line, you should be using the name or the registry name of the entity that you want to modify. eg: minecraft:cow or just cow.
      //Also, if you want to add all the entities from a mod, you can do `*modid`, it will add all the entities from that mod


      "whitelist": true,

      //On this line, true means it happens on only bloodmoon, false means all time other than bloodmoon.


      "onlyDrop": false,

      //On this line, true means spawn wont be modified, but the drops will be.


      "overwriteOriginalDrop": false,

      //On this line, true means it will cancel original drops of the mob, drop the specified drop(s) only.

      "experienceToDrop": 10,
      //the amount of experience to drop. If removeOriginalXPDrop is true, this is the amount to drop, if false, this amount will be added to the original amount

      "removeOriginalXPDrop": true,


      "drops": [

        //This is an array of item objects.


        {

          "name": "minecraft:iron_ingot",

          //registry name of the item you want to drop


          "minAmount": 1,

          //minimum amount of item that it will drop


          "maxAmount": 3,

          //maximum amount of item that it will drop


          "chance": 30

          //chance of dropping

        }

      ]

    }

  ],

  "harvest": [

    //all of the harvest moon configuration are exactly the same as bloodmoon


    {

      "name": "cow",

      "whitelist": true,

      "onlyDrop": false,

      "overwriteOriginalDrop": true,

      "drops": [

        {

          "name": "minecraft:iron_ingot",

          "minAmount": 1,

          "maxAmount": 3,

          "chance": 30

        }

      ]

    }

  ]

}