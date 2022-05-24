Type: ConsoleCommandHandler


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Void .ctor()
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> sortedDictionary = new System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand>()

		sortedDictionary..ctor()
		this.FullCommands = sortedDictionary
		System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		dictionary..ctor()
		this.CategoryDescriptions = dictionary

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.String,System.String> categoryDescriptions = this.CategoryDescriptions

		System.String string = .ToLowerInvariant()
		throw new System.NullReferenceException()
		Engine.Console.Commands.ListCommand listCommand = new Engine.Console.Commands.ListCommand()
		ulong local10 = 0

		listCommand..ctor(local10) //(Boolean collapseCategories)

		Engine.Console.Commands.ListCommand listCommand2 = this.RegisterCommand<Engine.Console.Commands.ListCommand>(listCommand) //(ConsoleCommandType command)
		Engine.Console.Commands.MultiCommand multiCommand = new Engine.Console.Commands.MultiCommand()

		multiCommand..ctor()

		Engine.Console.Commands.MultiCommand multiCommand2 = this.RegisterCommand<Engine.Console.Commands.MultiCommand>(multiCommand) //(ConsoleCommandType command)
		System.Action action = new System.Action()

		action..ctor(this, {'ClearConsole' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = new Engine.Console.DefaultConsoleCommand()

		defaultConsoleCommand..ctor("Console.Clear", "Clears all text from the console.", action) //(String command, String commandDescription, Delegate commandDelegate)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = this.RegisterCommand<Engine.Console.DefaultConsoleCommand>(defaultConsoleCommand) //(ConsoleCommandType command)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	Engine.Console.DefaultConsoleCommand RegisterCommand(System.String command, System.String commandDescription, System.Action commandDelegate)
		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = new Engine.Console.DefaultConsoleCommand()

		defaultConsoleCommand..ctor(command, commandDescription, commandDelegate) //(String command, String commandDescription, Delegate commandDelegate)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = this.RegisterCommand<Engine.Console.DefaultConsoleCommand>(defaultConsoleCommand) //(ConsoleCommandType command)
		return defaultConsoleCommand2



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	Engine.Console.DefaultConsoleCommand RegisterCommand(System.String command, System.String commandDescription, System.Delegate commandDelegate)
		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = new Engine.Console.DefaultConsoleCommand()

		defaultConsoleCommand..ctor(command, commandDescription, commandDelegate) //(String command, String commandDescription, Delegate commandDelegate)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand2 = this.RegisterCommand<Engine.Console.DefaultConsoleCommand>(defaultConsoleCommand) //(ConsoleCommandType command)
		return defaultConsoleCommand2



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	Engine.Console.DefaultConsoleCommand GetCommand(System.String command, System.String commandDescription, System.Delegate commandDelegate)
		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = new Engine.Console.DefaultConsoleCommand()

		defaultConsoleCommand..ctor(command, commandDescription, commandDelegate) //(String command, String commandDescription, Delegate commandDelegate)
		return defaultConsoleCommand



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	Engine.Console.DefaultConsoleCommand GetCommand(System.String command, System.String commandDescription, System.Action commandDelegate)
		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = new Engine.Console.DefaultConsoleCommand()

		defaultConsoleCommand..ctor(command, commandDescription, commandDelegate) //(String command, String commandDescription, Delegate commandDelegate)
		return defaultConsoleCommand



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	ConsoleCommandType RegisterCommand(ConsoleCommandType command)
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = this.FullCommands
		  = .

		System.String string = .ToLowerInvariant()

		fullCommands.set_Item()
		return command
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Void RemoveCommand(System.String command)
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = this.FullCommands

		System.String string = command.ToLowerInvariant()

		System.Boolean boolean = fullCommands.Remove(string) //(TKey key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Void RemoveCommand(Engine.Console.ConsoleCommand command)
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = this.FullCommands
		System.String command = command.Command

		System.String string = command.ToLowerInvariant()

		System.Boolean boolean = fullCommands.Remove(string) //(TKey key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Void TryCommand(System.String text, System.Boolean showInConsole)
		ulong local3 = 0

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.Char>(text, {'32' (constant value of type System.Char)}) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = text.IndexOf({'32' (constant value of type System.Char)}) //(Char value)
		    ulong local9 = 0

		    System.String string = text.Substring(local9, int32) //(Int32 startIndex, Int32 length)

		    System.Int32 int322 = text.IndexOf({'32' (constant value of type System.Char)}) //(Char value)
		    System.Int32 local14 = int322 + 1

		    System.String string2 = text.Substring(local14) //(Int32 startIndex)
		endif
        

		System.String string3 = text.ToLowerInvariant()
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = this.FullCommands

		System.Boolean boolean2 = fullCommands.TryGetValue(string3, local3) //(TKey key, TValue& value)

		if (boolean2 != False)
            goto INSN_1840A3A15
        endif

		System.String string4 = System.String.Concat("^rCOMMAND NOT FOUND>^0 ", text) //(String str0, String str1)

		Engine.Console.StunConsole.Write(string4) //(String message)

		Engine.Console.StunConsole.Write("") //(String message)
		return

		INSN_1840A3A15:

		if (showInConsole == False)
            goto INSN_1840A3A57
        endif

		System.String string5 = System.String.Concat()

		Engine.Console.StunConsole.Write(string5) //(String message)

		INSN_1840A3A57:

		System.SByte sByte = local3.System.IConvertible.ToSByte()

		if (showInConsole == False)
            goto INSN_1840A3A00
        endif
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	static System.Void ParseCommandString(System.String text, System.String& commandString, System.String& argumentString)
		commandString. = text
		argumentString. = ""

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.Char>(text, {'32' (constant value of type System.Char)}) //(IEnumerable`1 source, TSource value)

		if (boolean != False)

		    System.Int32 int32 = text.IndexOf({'32' (constant value of type System.Char)}) //(Char value)
		    ulong local7 = 0

		    System.String string = text.Substring(local7, int32) //(Int32 startIndex, Int32 length)
		    commandString. = string

		    System.Int32 int322 = text.IndexOf({'32' (constant value of type System.Char)}) //(Char value)
		    System.Int32 local12 = int322 + 1

		    System.String string2 = text.Substring(local12) //(Int32 startIndex)
		    argumentString. = string2
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Void ClearConsole()
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField
		System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>> _WrittenText = UI._WrittenText

		_WrittenText.Clear()
		Engine.Console.IConsoleUI iConsoleUI = UI._UI

		if (iConsoleUI != 0)
		endif
        

		Engine.Console.StunConsole.Write("Console has been Cleared.") //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Boolean TryFindCommand(System.String text, System.String& remainingArgumentString, Engine.Console.ConsoleCommand& command)

		Engine.Console.PublicInterface.ConsoleCommandHandler.ParseCommandString()

		System.String string = local4.ToLowerInvariant()
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = this.FullCommands

		System.Boolean boolean = fullCommands.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Boolean TryFindCommandByName(System.String commandName, Engine.Console.ConsoleCommand& command)

		System.String string = commandName.ToLowerInvariant()
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = this.FullCommands

		System.Boolean boolean = fullCommands.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleCommandHandler
	System.Void SetCommandCategoryDescription(System.String category, System.String description)
		System.Collections.Generic.Dictionary`2<System.String,System.String> categoryDescriptions = this.CategoryDescriptions

		System.String string = category.ToLowerInvariant()

		categoryDescriptions.set_Item(string, description) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()


