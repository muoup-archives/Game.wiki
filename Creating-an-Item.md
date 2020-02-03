## Creating Item Class
To start, create a new class inside of com/Game/Item/(appropriate folder). This class should extend the Item or one of its subclasses. Be sure to import the constructor needed, you do not have to change the constructor, just leave it as it is intended.

Additionally, some other item properties that are not apart of the constructor can be set such as:
* option[] - an array of all of the right-click options.
* equipStatus - an int that represents the AccessoryManager equip slot that the item should take up. Use the preset ints in AccessoryManager for clarification.
* armor - armor value that is added to the player when the item is equipped. This can be changed in setData()
* itemRequirement - the requirement needed for the player to equip the item, void if equipStatus = -1

## Additional Subclasses
* Weapon - self-explanatory, guide in the future. (Sub-Sub-Classes such as BowWeapon and DaggerWeapon)
* Usable - if the item is left-clicked a green ring surrounds the item and the item may be used on another item in the inventory. use(int index) is called when the item is used on another.

## Listing Items
If you go to ItemList.java, you will see a very long list of enumerators. To make a new one, put a new enumerator at the bottom of the list with one constructor argument, a new instance of your item class, with all of the previous constructor arguments. Make sure that the item id is exactly one more than the item above it.

## Functionality Method List
Inside of the Item Class, here are the methods that may be used for certain item events.

* onClick(int index) - When the item is clicked in the inventory, this method is called along with the inventory index that was clicked.
* setData(int data) - When the data value of the item is changed (used for multiple item states), this method is called in order to have the item image or stat changes when the data is changed.
* rightClickIdentity(int index, int option) - When the item is right-clicked and an option is chosen, this method is called with the inventory index and the option that was chosen (index 0 is at the top).

Other methods can be found in the Item.java class.