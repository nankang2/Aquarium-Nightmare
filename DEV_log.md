# CS415FinalProject



## Updates
2023/3/28:
Nan Kang: create template, add inventory features

2023/3/30
Nan Kang:
1. Add inventory features:
1.1 Player can open the inventory in the game by pressing the tab key and close it by pressing the button in the upper right corner.
1.2 Player can add non-stackable and stackable objects to the inventory by focusing on them with the interaction dot on the screen and pressing E.
2. Optimize the item inspection:
2.1 when viewing an item, player can no longer move or rotate view, but player can rotate the item by scrolling the mouse wheel (press E to view the item and press R to return it)

2023/4/6
Nan Kang:
1. Add inspecting item in backpack:
1.1 Add a panel behind item description
1.2 Be able to inspect item by right click the slot
1.3 Be able to drop item back to backpack by pressing R
2. Add holding item in backpack:
2.1 Be able to grab item by left click the slot
2.2 Be able to drop item back to backpack by pressing R

2023/4/7
Nan Kang:
1. Fix inventory issues:
1.1 Disable hold/inspect item when already holding/inspecting one
2. Add new feature to player:
2.1 Add holding flag and holding item id to player bp

2023/4/10
Nan Kang:
1. Complete the basic function of the journal
1.1 go to prev/next page
1.2 show "lost page" if page is not found
1.3 flip audio
1.4 pick up pages

2023/4/11
Nan Kang:
1. Add info panel puzzle
1.1 be able to remove and delete holding item when it is consumed

2023/4/12
Nan Kang:
1. Add puzzle: drawer with lock
2. Inventory Debug:
2.1 BUG(solved): item with simulated physics cannot attach to camera

2023/4/13
Nan Kang:
1. add 2 type of prompt trigger box
2. solve drawer issue(Journal will drop off when open the drawer too fast)
2.1 Add colider to both sides of the drawer
3. Update journal paper models.
4. Add lab lock
5. Link dialogue box

2023/4/15
Nan Kang:
1. Construct a CD player
1.1 Set Item CD1 
1.2 Set password system to CD player
1.3 Set placing CD motion