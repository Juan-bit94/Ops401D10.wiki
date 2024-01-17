# Cmdlet Structure & Help
## What is a cmdlet?
- Its a lightweight command that performs a single function
- Used throughout the Windows PowerShell environment.
- Runtime invokes cmdlets depending on the automation scripts used at the command line.
   - Can be invoked by Windows PowerShell API
- Has more than 200 basic core cmdlets available by Windows PowerShell
- is a .ps1 extension
- Each cmdlet has a help file that provides details such as:
   - Description, including description of parameters
   - Syntax
   - Example of use:
      - Cmdlet format is straightforward using a verb-prefix_singular_noun method. And they usually perform an action and return a .NET object to next command. 
      - They implement a class that is retrieved from one of the cmdlet base classes. And cmdlet operations declare an attribute that identifies derived class, defines public properties associated with the derived class, and override one or more processing methods in order to execute results.
## How do Cmdlets differ from commands?
- Cmdlets are instances of .NET classes and are not considered as a standalone executables. 
- Can be created with less than a dozen lines of code. 
- Process input object from pipeline.
## Commonly used cmdlets
- Here is a list of popular cmdlets
- **Copy-Item** : Copies file(s)
- **Get-Location** : Gets the directory that the user is in.
- **Move-Item** : Moves file(s) 
- **New-Item** : Creates a new file or directory 
- **Remove-Item** : Deletes a file or directory 
- **Rename-Item** : Renames file(s) 
- **Set-Location** : Changes directory 
- When you start working with PowerShell, you will find yourself getting more familiar with these to start with. 
- Example: We will use the Set-Location and this simply changes directory in PowerShell. 
   - PS C:\> Set-Location ".\Documents and Settings"