## This tutorial will guide you through the process of creating your first engine and exporting it to KSP.

![](https://imgur.com/DSvIuzF.png)

Click the green '+' button to add an engine to the list.

***

![](https://imgur.com/gCROjod.png)

Double click a field to open edit mode. Commit your change by clicking Enter, ok clicking off the field. Press Escape to discard the changes. This applies to the list name as well. Don't forget to mark the engine as 'Active' (First checkbox field). **Inactive engines will not be exported**. (They will still be saved to the engine list).

***

![](https://imgur.com/z9Uy0bW.png)
Base64 string of this engine:
*`AA0BBABSUzI1nu+nxks3DEAAAAAAAM6hQAAAAAAA4HZAzczMzMxEfEACAAMAAAAAAAAA8D8BAAAAAAAAABhAMzMzMzMzA0AzMzMzMzMRQAAAAAAAACVAQJwAAAAAAAAAQFBAAQAAAAABAAEBWAIAADMzMzMz01hAmpmZmZn5WEAAAAAAAMBYQDMzMzMz81hAAAAAAAAAAAAAAgAJAFYAsHELAAUAUlMtMjUBCgBSb2NrZXRkeW5lAfEAVGhlIEFlcm9qZXQgUm9ja2V0ZHluZSBSUy0yNSwgb3RoZXJ3aXNlIGtub3duIGFzIHRoZSBTcGFjZSBTaHV0dGxlIG1haW4gZW5naW5lIChTU01FKSwgaXMgYSBsaXF1aWQtZnVlbCBjcnlvZ2VuaWMgcm9ja2V0IGVuZ2luZSB0aGF0IHdhcyB1c2VkIG9uIE5BU0EncyBTcGFjZSBTaHV0dGxlIGFuZCBpcyBwbGFubmVkIHRvIGJlIHVzZWQgb24gaXRzIHN1Y2Nlc3NvciwgdGhlIFNwYWNlIExhdW5jaCBTeXN0ZW0gKFNMUykuIAAAAAAAAAAAAAAAAAAAAAEAAAA=`*

Once you've created your engines, save the list. You can download it as .enl file, or save in browser cache. You can use base64 string to easily share engine lists with others.

(Please, **please**, make sure the cache actually works on your browser by saving and loading an empty engine. I've never used browser's localStorage before and I'm not sure how much can I trust it to reliably save data).

***
![](https://imgur.com/Szt8D18.png)

Finally, you can export the engines. You may need to fix some errors in the list before exporting the engines. Press the 'Validate' button to look for errors.

Exporting will download a .zip file. The file will have a 'GenericEngines' folder inside. That is the mod. Drop the 'GenericEngines' folder in KSP's GameData directory. The actual .cfg file with the engines will have the same name as the engine list.

***
![](https://imgur.com/zA5RZue.png)

That's it! Now launch KSP and check if the engine's there.