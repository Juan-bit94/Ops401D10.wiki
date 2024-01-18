# Syntax, Help, & Conditionals
## Understanding PowerShell cmdlets
- To understand cmdlets and PowerShell, its important to draw some distinctions among terms.
- Some of these terms have widely separate meanings in the computer world. Understanding how they relate to PowerShell and how they interrelate to each other, forges the way to mastering PowerShell because they are an important relationship specific to learning PowerShell.
- The first term is cmdlet. These are the core commands of PowerShell, the native commands so to speak. Its important to understand that's it's okay to call PowerShell cmdlets commands. 
- With that said, there is a very real difference between cmdlets and functions.  
   - Functions, they are named sets of PowerShell commands that perform repeating set of tasks. It is safe to draw an analogy between functions as they relate to programming languages and functions as they relate to PowerShell, same idea. 
   - Script, its a set of commands that perform repeating sets of tasks, like functions, they're comprised of PowerShell cmdlets. The main distinction is that scripts are often thought of as saved text files that can be launched at any time.
- Its a bit of splitting hairs because functions are often created and saved as scripts. 
   - External commands, they are non-native commands (DOS commands for example), it worth putting them in the mix, because while they can be relatively transparent in terms of working with PowerShell, they are not native PowerShell commands, they are not cmdlets. They are simulated commands that build a bridge between DOS and PowerShell. They are there for compatibility and to ease the transition between other CLIs and PowerShell. 
## Understanding Cmdlets
- Cmdlets are applications
   - .NET commands in C#
   - Compiled
- In practical terms, what really sets PowerShell cmdlets aside from their counterparts in other CLIs is that they are applications. Actual .NET commands written in .NET languages like C#. They have a very distinct and it's relatively safe to say rigid syntax, verb-singular_noun.
- To be clear, that's any PowerShell cmdlet that comes from Microsoft, you will not find any exceptions, and there are about 100 approved verbs mandated by the PowerShell teams, but beyond the team, you can't enforce it.
- If you create your own cmdlet, you choose anything you like. Now you probably have guessed that this is a bad idea, and even if you do create your own cmdlets, you should adhere to the PowerShell standard, since it means stability and standardization and those are good things. 
- PowerShell commands have two primary forms:
   - Cmdlets
   - Functions
- PowerShell commands have two primary forms, cmdlets and functions. All it means is that a user can use a single cmdlet or a group of the as a function.  
- Cmdlets are written in compiled .NET languages like C#
- Function is a collection of PowerShell cmdlets.
- Cmdlets and functions are typically packages 
## Cmdlet Fundamentals 
- **Get** is the most common verb in PowerShell
- Noun is always singular 
   - Get-Process | not Get-Processes 
   - Get-ChildItem | not Get-ChildItem
- PowerShell is generally **case-insensitive** when it comes to cmdlets. 
## Using Get
- Let's start by clicking on the Windows button, right click on Windows PowerShell and choose Run As Administrator. Now the most commonly used verb in the PowerShell command library is Get. 
- As the name implies, Get retrieves something.  
   - Example:
      - **get-command**
   - I can type the above get-command, now I will get to see a list of all the PowerShell functions, cmdlets, and aliases. 
   - get command has its own aliases, gcm. run gcm and you will get the same results. 
- Now there are a ton of PowerShell functions, cmdlets, and aliases. Having them all be displayed is not very useful, so you could use wildcards to drill down. 
   - Example:
      - **gcm a\***
   - The command above will show you all the PowerShell commands beginning with A.     
- If you want to use get with a specific PowerShell feature, for example, to see the drives that PowerShell is using, you can use this command **get-ps**, for PowerShell, drive.  
   - You will notice after running the cmdlet, how more than just local drives are displayed. There are actually registry entries, network drives, and even variables. 
   - You can call up help for get-psdrive to understand what you are looking at.  
   - Example:
      - **get-help get-psdrive**
- Get is widely used and it's safe bet that as you work with PowerShell, you are going to want to use help to find the various get functions and cmdlets in PowerShell. 
## Working with Modules 
- This section will discuss modules and working with them in PowerShell. 
- Modules in PowerShell have two states, loaded and unloaded. In order to work with a module it has to be loaded. So if we want to see just the loaded modules, just type in **get-module** and press enter. 
- To see the list of all available modules, you can type the following: **get-module -listavailable** and press enter. 
- You will see a ton of unloaded modules, if you see a module you want to load, use the gcm (alias for get command). put a space -module and then the name of a module, lets say its the applocker one. 
   - Example:
      - **gcm -module applocker**
    - After entering the above cmdlet, you will get some information on applocker.
- Now to remove a module, run the following cmdlet
   - Example:
      -** remove-module applocker**  
- Keep in mind, that when you load a module, you will see different cmdlets that you can use.
- To see all available functions doe branchcahe, run the following cmdlet
   - Example:
      - **gce -module branchcache**
- The above cmdlet will give you the ability to see right away when you load something exactly what's available to you once that module is loaded. 
## Help Syntax
- It may seem odd to discuss at great length a help file system, but knowing this helps when you understand PowerShell a bit better, and the scope and breath of its functionality, it becomes really easy to understand why it Help is an important topic when discussing PowerShell. The help system itself is expansive and I'll suggest right off the bat, that you find yourself turning to help more than you normally would with other applications, and that speaks to the all encompassing power of PowerShell. 
- Now it all starts with Get-Help, the main help command in PowerShell.
   - **Get-Help \[cmdlet\] \<parameters\>** 
- You follow the get-Help with whatever function alias or cmdlet you need help on and any applicable parameter's.
   - Example 
      - **Get-Help Get-EventLog**  
- PowerShell Help is not limited to your local system. You'll use the local help a lot, but you also have the option of going online to delve deeper. PowerShell Help should be updated routinely because there's always new functionality and information that gets added to help.
- There are two alternate commands, man and help that works as well.
- Note that these only work for commands and they specifically show one screen at a time, similar to piping the more switch to the Get-Help cmdlet.
# PowerShell characters and pipes
- PowerShell Help can also take advantage of numerous characters, and the piping character.
   - Example:
      - * (wildcard) the asterisk is a wildcard that works like in other applications, revealing everything (show all).
      - | (pipe) the pip character is the shift of the backlash key normally found above the entre key. And if you've done any work with Linux or Unix, then you know how its used. You can use pipe with more to pause when the screen gets filled using enter to continue one line at a time and space to continue one screen at at time.  
      - ? The question mark is used in place of Get-Help used for cmdlet help
         - Example: Get-Command -? 
## Going Deeper into Help
- Advanced syntax can dig right into help specifics (like synopses):
   - Example:
      - **Get-Help * | Where { $_synopsis -Match "path" } | ft name, synopsis -auto**
   - Like synopses for example, and the example here searches the synopsis of all help functions, cmdlets and aliases, and returns anything that contains the string path. The main takeaway here as I kind of indicated earlier, is that mastering Get-Help is its own major topic, and it will become a regular part of your routine when you're working with PowerShell.
## Understanding PowerShell Help File syntax
-                   