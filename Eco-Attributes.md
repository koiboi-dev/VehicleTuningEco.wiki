# Intro
Here is a list of descriptions for every attribute, keep in mind this is just what I have inferred. Ill try not to describe things that already have a description written in the [API Docs](https://docs.play.eco/api/server/), I also strongly reccomend reading [this](https://discord.com/channels/254025510651297802/273246138835009548/1202707424000090257) discord guide on the ECO discord server.

Its also very important to learn [properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties) as all AutoRPC's must implement them. Its STRONGLY recommended to use backing fields to implement your variables, especially if they change due to user input as they give you significantly more control over the variable.

# Attributes, RPC's and IController
**RPCs** - RPC's, or Remote Procedure Calls, are a remote call to a function from a network client. When the client sends data to the server it does so through an RPC call.

**[Autogen]** - Automatically generates the client view for this variable, allowing it to be displayed.

**[AutoRPC]** - Automatically creates the RPC needed for synchronisation between the client and server.

**[SyncToView]** - This tell the server to keep this synchronized with the client, if this.Changed() is called on it the server will send the RPC needed to the client.

**[UITypeName("string")]** - This tells the client how to display the given variable, the strings given determine how it will look.

So far I know of the following types:
- StringTitle
- StringDescription
- ItemInput
- BigButton
- Button

But there are many more, although I cannot find a comprehensive list. 

**[Serialized]** - This marks the variable for saving when the server shuts down, this will then be written to the game files.

**[Eco]** - An all in one attribute which implements Autogen, AutoRPC, SyncToView, PropertyScanning and a Property Explanation. If you add this to a variable it will be fully synchronized with a client and ready to use. You can combine this with UITypeName to choose a specific property box.

**[HideRoot]** - Used to hide the variable name for a list.

**[VisibilityParam("string")]** - This checks the given boolean name in "string" and if it true displays variable to the user, otherwise hides it.

**[RPC]** - Attach this to a method that returns void, this will display it as a button for the client and will be called when pressed. You can also put Player parameter into the method, letting you get the player that pressed the button.

**[PropReadOnly]** - Should stop the client from writing to the variable, bit finicky though.

**[DependsOnMember]** - This tells ECO that if the depended member changes, this one should as well. This means that if B depends on A, and A has a this.Changed function called on it, B should also resync with the client.

**[Range(float, float)]** - The max range of numbers that ECO will allow the increment buttons to go to (those + and -'s on the side of a number). However, it doesn't hard limit the value, so you will need to implement that yourself.


**IControllers** - IControllers are classes that have a unique ID so they can be synchronised with the client and server.

**this.Changed(nameof(variable))** - This function is applicable to all IControllers and tells ECO that the value given has changed and must be resynchronized with the client, otherwise if the server changes code it may not apply fully.

