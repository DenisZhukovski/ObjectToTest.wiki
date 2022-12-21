The main idea is to detect the objects that can be considered as "Shared Objects". It means that object was used more than once and belongs to different objects.

![Shared Objects](https://raw.githubusercontent.com/DenisZhukovski/ObjectToTest/master/docs/SharedObjects.Detection.drawio.svg)

The diagram above shows 3 major reasons when an object can be considered as shared. Each reason marked with its own color.

- Circular reference.
- Multiple usage by different objects.
- Multiple usage by the same object.

Shared objects implementation can be found [here](https://github.com/DenisZhukovski/ObjectToTest/blob/master/src/Core/SharedObjects.cs)