### Diffing

The **Custom Shields Patch** allows the client to handle up to 127 new Shield appearances, and also, can assign Shield appearances to any ItemID, not limited to ID ranges as it is by default.

When applying the patch, it will prompt you to select the new maximum ViewID for the table:

![](https://i.imgur.com/k0peGmx.png)

### Support Files

Upon selecting the new desired limit, and applying all other Diffs in your Client, a couple of LUA, available in the input folder of the WARP software, will be required.

* ShieldTable.lub
* ShieldTable_F.lub

Those files should be added to **Luafiles514\Lua Files\Datainfo**.

It is also necessary to edit ShieldTable_F.lub to set the new ViewID (appearances) limit on line 19 of the file. 
It should be set as the same value of the input from the diffing process:

    Max_Shield = 127

Shields Sprites must be added in the correct folders, under **sprite\¹æÆÐ\**

Having all files in place, it's time to edit the other LUA: ShieldTable.lub
In this file, there are 4 tables to be edited if you're adding a new Shield.

For this guide, MYSHIELD will be used as an example.

### Shield Types:

Shield Types (STs) are how the ViewIDs, or appearances, for the Shields are called, and for them, we assign a specific number or ID.

    ST_MYSHIELD = 7,

With that line, MYSHIELD is now the Shield Type (ST) 7, we can move to the next table:

### Shield Items:

The Shield Items (SI) table identifies certain Item IDs (IDs of item_db or itemInfo) as Shields, so the client recognizes them and is able to display the actual sprite of the Shield.

So, for it to work properly, it's necessary to select an Item ID to use as the new Shield:

    SI_MYSHIELD = 51001,

### Shield Name Table:

Next, just like headgears or robes, it is necessary to assign an identifier so the ST knows which files to look for using a suffix on their SPR/ACT when the client tries to render the Shield sprite on the character.

In this demonstration, the Shield Type (ST) MYSHIELD is set to look for SPR/ACTs with the suffix "_MYSHIELD" when called by the client.

    [Shield_IDs.ST_MYSHIELD] = "_MYSHIELD",

### Shield Map Table:

Lastly, it's time to assign a Shield Type (ST) to the Shield Item (SI) to be added.

    [Shield_IDs.SI_MYSHIELD]	=	Shield_IDs.ST_MYSHIELD,

So, when the Client asks for the appearance assigned to the SI 51001, it will render the ST 7.

### ItemInfo and ItemDB

To finish the implementation of the Shield appearance, the Shield Type ID needs to be added in the **Class** field in your ItemInfo and to the **View** field in your item_db, in this example, ST is 7.