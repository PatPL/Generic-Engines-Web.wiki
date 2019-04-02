This tutorial will show you how to create your own multimode engine using the example of [RD-701](https://en.wikipedia.org/wiki/RD-701)

***

![](https://imgur.com/qHz4x69.png)

First, create a new engine, mark it as active and set Polymorphism to 'Multimode Master'. Then enter values of the primary mode of the engine.

***

![](https://imgur.com/AUpC2H5.png)

Next, either create another engine or duplicate the previous engine. Set its Polymorphism to 'Multimode Slave' and set previous engine as its master. You might have noticed, that some values were greyed out. They can't be changed, and will inherit master's values.

Keep in mind, contrary to 'Multiconfig Master' engine, 'Multimode Master' engine can only have one 'Multimode Slave' engine.

***

Then, export the engines. If you encounter any validation errors, Press 'Validate' to see a list of the errors. You can't export engine list with validation errors.

The engine should show up in game. You can toggle the mode using 'Toggle Mode' button. Automatic switching doesn't work.

![](https://imgur.com/mqxMgEs.png)

Base64 string of this list:
*`AA0BCABSRC03MDEtMY2XbhKDwO4/AAAAAABAn0AAAAAAAKB0QAAAAAAA8HlAAwACAAAAAAAACIdAAQAAAAAAAHByQAMAAAAAAABYrkBmZmZmZmYCQAAAAAAAABhAAAAAAAAAJECgDwAAAAAAAAAAWUABAAAAAAEAAAAAAAAAAAAAABAAAQCCAMDUAQAGAFJELTcwMQEKAEVuZXJnb21hc2gBKQJSRC03MDEgKFJvY2tldCBFbmdpbmUgNzAxKSAtIGxpcXVpZC1mdWVsIHJvY2tldCBlbmdpbmUgZGV2ZWxvcGVkIGJ5IEVuZXJnb21hc2gsIFJ1c3NpYS4gSXQgd2FzIHByb3Bvc2VkIHRvIHByb3BlbCB0aGUgcmV1c2FibGUgTUFLUyBzcGFjZSBwbGFuZSBiZWZvcmUgY2FuY2VsbGF0aW9uIG9mIHRoaXMgcHJvamVjdC4gVGhlIFJELTcwMSBpcyBhIHRyaXByb3BlbGxhbnQgZW5naW5lIHRoYXQgdXNlcyBzdGFnZWQgY29tYnVzdGlvbiBjeWNsZSBhZnRlcmJ1cm5pbmcgb2Ygb3hpZGl6ZXItcmljaCBob3QgdHVyYmluZSBnYXMuIFRoaXMgZW5naW5lIGhhcyB0d28gbW9kZXMuIE1vZGUgIzEgdXNlcyB0aHJlZSBjb21wb25lbnRzOiBMT1ggYXMgYW4gb3hpZGl6ZXIgYW5kIGEgZnVlbCBtaXh0dXJlIG9mIFJQLTEgLyBMSDIgd2hpY2ggaXMgYXBwbGllZCBmb3IgbmVhciBlYXJ0aCBzdXJmYWNlIGNvbmRpdGlvbnMuIE1vZGUgIzIgYWxzbyB1c2VzIExPWCwgd2l0aCBMSDIgYXMgZnVlbCBpbiB2YWN1dW0gd2hlcmUgYXRtb3NwaGVyaWMgaW5mbHVlbmNlIGlzIG5lZ2xpZ2libGUuAAAAAAAAAAAAAAAAAAAAAQEAAAANAQgAUkQtNzAxLTKNl24Sg8DuPwAAAAAAAJlAAAAAAAAAaUAAAAAAAMB8QAIAAwAAAAAAAOBuQAEAAAAAAAA0l0BmZmZmZmYCQAAAAAAAABhAAAAAAAAAJECgDwAAAAAAAAAAREABAAAAAAEAAAAAAAAAAAAAABAACgCCAMDUAQAGAFJELTcwMQAAAAAAAAAAAAAAAAAAAAAAAQIIAFJELTcwMS0x`*