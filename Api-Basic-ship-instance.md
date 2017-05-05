# ships instance
If you have ever used Ships you will know that a ship will have a instance of the physical ship and a ShipType that holds the basic rules of the ship. This is a basic tutorial on how it works.

Ships has a instance for the ShipType, StaticShip and the Ship itself. Ships has multiple instances for the ship itself. This is mainly for custom implementation of ships however in more reasent versions of Ships there is a very basic class to create a snapshot of a ship.

To start with anything on a Ship you first need a instance. Here is how
**_this example will work on ships 6 alpha 1_**
`String shipName = "name";
LiveShip ship = Loader.getShip(shipName);`

**_this example will work on ships 5.0.1.9_**
`//will add later`

As stated before, the classes could be usful. 
**_this example will work on ships 6 alpha 1_**
Ships 6 simply upcasts to the type of Ship. 
`Airship airship = (Airship)ship;`
**_this example will work on ships 5_**
