
# General structures:

The base structure/class of most objects in reborn is RemoteObject, basically it’s anything object that has a direct pointer to it which is the base of Characters, BattleCharacters, RemoteWindows, AgentInterface etc. Main attributes are that it has the properties: Pointer, VTable, IsValid. Which means if you need the pointer of a certain RemoteWindow you can do ContentsFinderMenu.Pointer or same for Core.Me.Pointer. 


# RemoteWindows
First I’ll focus on RemoteWindows. They are the ones most needed to be reversed. One of the main reasons to reverse part of a remote window is to be able to use SendAction to press a certain button or simulate clicking on a part of the window. While you can just randomly try parameters to use sendaction on there is an easier way using Cheat Engine. First you’ll need the current offset of the SendAction function for the current client version, these offsets only change when client updates are released. For simplicity's sake you can run this command in reborn console to get the an offset in the SendAction function I use to set a breakpoint. _This is not the SendAction offset RB uses, it calls a function that calls this function which this memory offset is for a line after it handles the stack_
```cs
ClearLog();
var patternFinder = new GreyMagic.PatternFinder(Core.Memory);
IntPtr SendActionBreakpoint = patternFinder.Find("48 85 C0 74 ? 48 89 18 4C 8D 70 ? 49 8B C6 48 85 DB 74 ? 89 30");
string address = string.Format("{0:X}",Core.Memory.GetRelative(SendActionBreakpoint).ToInt64());
Log("ffxiv_dx11.exe+" + address);
```
That will give you a result such as `ffxiv_dx11.exe+4F177D`.
Now load up CheatEngine, Attach it to ffxiv_dx11.exe and add a new address manually and for the address paste in the result from the above command so for this version it's `ffxiv_dx11.exe+4F177D`
***Picture Screen1***
Then right click that address and hit disassemble this memory region. This is the line you'll want to set a breakpoint on. 

Now a lot of things trigger this function including some mouse over and almost every mouse click so at this point it's important to have the window open that you want to get the info on. Once the window is open in the client right click that line in CE and `Set Breakpoint (F5)`. Then click the button you want in the client. The game will freeze and cheat engine will move to the break screen. For this example i'm going to use the trust window and click the Register for Duty button.

