# Creating a project
To create .NET plugin for Commfort using WCFSharp, you'll need to create **Class Library** project using any of .NET languages: C#, VB, F# or whatever you'll like.

**Your project MUST target .NET Framework version of 4.5 or higher.**

![Creating a project](http://i.imgur.com/NwMlN59.png)

Next, you'll need to reference WCFSharp library, either the project or built DLL. To reference a DLL you need to place your DLL somewhere, then open the project references and add it. 
**YOU DON'T NEED TO REFERENCE WCFSharpWrapper.dll.**

![Adding a reference](blob:http://imgur.com/4dd32589-e379-43a6-97a5-caa194ec759a)

# Adding entry point to your plugin
After adding a reference you'll need to put a public static void somewhere in the code and mark it with [PluginStart] attribute. 
Be sure to add `using WCFSharp;` `and using WCFSharp.Types;` to your using list.

![Adding entry point](http://i.imgur.com/9tADKWn.png)

# Creating event handler class
Then you'll want to subscribe to Commfort events.
To do so, you'll need to create a basic class and add methods to it.
As for now you don't need to mark those methods with attribute.

Methods of this class must accept only one argument, and it must be either one of `Commfort.Client.Events` or `Commfort.Server.Events`. The server events are not yet implemented.

![You can use IntelliSense to see what events there are](http://i.imgur.com/BdyXiIy.png)

If method's argument list doesn't match any of WCFSharp's registered events, it won't be called.
Method must have return type of `async Task` only.

![Very simple event handler](http://i.imgur.com/n1PMHst.png)

After creating your own event handler you'll need to register it using `Commfort.Events.RegisterEventHandler(object Handler)`. Pass an instance (yes, instance) of your event handler to it.
After all of this, uour plugin code must be like this:

> > > public class Main
> > > {
> > >     [PluginStart]
> > >     public static void PluginStart()
> > >     {
> > >         Commfort.Events.RegisterEventHandler(new EventsHandler());
> > >     }
> > > }

> > > public class EventsHandler
> > > {
> > >     public static async Task OnMessage(Commfort.Client.Events.MessageEvent e)
> > >     {
> > >         if (e.Message == "!command")
> > >         {
> > >             await Commfort.Client.SendMessageAsync(e.Channel, $"{e.User.Name}> You just used sample command!");
> > >         }
> > >     }
> > > }

Compile your Class Library and place it inside the **Commfort/NetPlugins** folder. Load your Commfort chat and feel free to test it out! Note that you don't have to copy WCFSharp.dll too.

![The actual command being executed by someone with name Winter Wyvern](http://i.imgur.com/4ujjMkE.png)

