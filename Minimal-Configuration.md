## Minimal Configuration
Insert the plugins in the following order:  
* LeUtilities  
* easystar.js
* LeTBS  
* LeTBSConfig  
* LeTBSWindows  
* LeTBSTurnOrderA  
* Adds-on  

[**easystar** is a fast and reliable path finding librairy](http://www.easystarjs.com/).   

The system need a special folder to locate graphics. Create a folder **LeTBS** inside **img**.
In that folder create the following ones: **Battlers**, **Projectiles**, **Status**, **TurnOrder**. In that same folder you should also have some graphics required for the system.
I suggest you to simply copy/past the **img/LeTBS** folder from the demo.

Then, copy/paste your actors charset inside **img/LeTBS/Battlers**. Rename them so each file match the actor’s name plus `_idle`. So if your actor’s name is Harold, is sprite should be named `Harold_idle`. 
Sprite configurations will be explained further but this is a minimal configuration to run properly the system.

## Tag configuration
The system uses an unique tag to configure the database.

    <letbs>
    …
    instruction
    another instruction
    </letbs>

