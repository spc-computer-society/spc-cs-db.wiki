# 9. Encapsulation

Encapsulation is, essentially, data hiding. It prevents others which have this object from accessing internal data you might want to hide. You might think that this is an extra layer of complexity that we don't actually need, but encapsulation provides you, the developer, greater flexibility to change your class and how it interfaces with other code.

First, encapsulation is often provided by several **access modifiers** such as ```public```, ```private``` and possibly ```protected```. ```public``` properties can be accessed by outside code directly and often can be modified. This may make your object invalid if something which you assume is within a range may be changed. 