Serializing files is something that could be very handy in some situations. I made this serializer script for a simple way of serializing data with a bit of security behind.

#### Serializer.cs:
This class is the one responsible for the file serialization. It can handle corrupted files and have an encryption option.

To use the serializer you will need a data converter, which job would be to convert a data structure to a serializable string. There are 3 data converter available.

* XMLConverter.cs
* JSONConverter.cs
* BinaryConverter.cs

![](https://i.imgur.com/Jrsz6cH.jpg)

For more information check out the serializer demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Tools/Serialization/SerializationExample1.cs)).