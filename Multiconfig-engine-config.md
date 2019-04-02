This tutorial will show you how to create your own Multiconfig engine using the example of [J-2](https://en.wikipedia.org/wiki/Rocketdyne_J-2#Specifications)

***

![](https://imgur.com/Y9eDCIE.png)

First, create a new engine, mark it as active and set Polymorphism to 'Multiconfig Master'. Then enter values of the base variant of the engine.

***

![](https://imgur.com/bJzQ6kp.png)

Next, either create another engine or duplicate the previous engine. Set its Polymorphism to 'Multiconfig Slave' and set previous engine as its master. You might have noticed, that some values were greyed out. They can't be changed, and will inherit master's values.

***

Then, export the engines. If you encounter any validation errors, Press 'Validate' to see a list of the errors. You can't export engine list with validation errors.

The engine should show up in game. You can change the config using 'Engine Show GUI' button in VAB/SPH.

![](https://imgur.com/89Wazve.png)
![](https://imgur.com/VtcfQec.png)

Base64 string of the list:
*`AA0BCABKLTItQmFzZTVeukkMAvc/ZmZmZmYkkEAAAAAAAABpQAAAAAAAUHpAAgADAAAAAAAAAABAAQAAAAAAAAAmQAAAAAAAAABAAAAAAAAADEAAAAAAAAAYQCADAAAAAAAAAIBRQAAAAAAAAQABAdsBAAAAAAAAAIBYQDMzMzMz81hAAAAAAADAV0DNzMzMzMxYQAAAAAAAAAAAABIACgBSACBOAAADAEotMgEKAFJvY2tldGR5bmUBaABUaGUgSi0yIHdhcyBhIGxpcXVpZC1mdWVsIGNyeW9nZW5pYyByb2NrZXQgZW5naW5lIHVzZWQgb24gTkFTQSdzIFNhdHVybiBJQiBhbmQgU2F0dXJuIFYgbGF1bmNoIHZlaGljbGVzLgAAAAAAAAAAAAAAAAAAAAEDAAAADQEEAEotMlNmZmZmZmb2PwAAAAAAypFAAAAAAAAAaUAAAAAAAEB7QAIAAwAAAAAAAAAAQAEAAAAAAAAAJkAAAAAAAAAAQAAAAAAAAAxAAAAAAAAAGEBSAwAAAAAAAAAATkAAAAAAAAEAAQHbAQAAAAAAAACgWEBmZmZmZvZYQAAAAAAAAFhAmpmZmZnZWEAAAAAAAAAAAAASAAoAUwAgTgAAAAABCgBSb2NrZXRkeW5lAQsASi0yUyBjb25maWcAAAAAAAAAAAAAAAAAAAABBAgASi0yLUJhc2UADQEEAEotMlgtsp3vp8YDQAAAAAAAeJRAAAAAAAAAaUAAAAAAAAB8QAIAAwAAAAAAAAAAQAEAAAAAAAAAJkAAAAAAAAAAQAAAAAAAAAxAAAAAAAAAGECwBAAAAAAAAAAASUAAAAAAAAEAAQHRAQAAAAAAAADAWECamZmZmflYQAAAAAAAQFhAZmZmZmbmWEAAAAAAAAAAAAASAAoAWQBQwwAAAAABCgBSb2NrZXRkeW5lAQsASi0yWCBjb25maWcAAAAAAAAAAAAAAAAAAAABBAgASi0yLUJhc2U=`*