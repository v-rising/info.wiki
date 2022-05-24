Type: ListCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ListCommand
	System.Void .ctor(System.Boolean collapseCategories)
		System.Int32 1 = 1

		base..ctor("List", 1) //(String command, Int32 argumentCount)
		ulong local3 = 0
		this._CollapseCategories = collapseCategories

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Lists all existing commands and categories. To see commands in a category, typ the command as an argument."



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ListCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Engine.Console.StunConsole.Write("") //(String message)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    Engine.Console.StunConsole.Write("-- Listing root level commands and categories -- ") //(String message)

		    Engine.Console.StunConsole.Write("") //(String message)
		    System.Collections.Generic.List`1<Engine.Console.ConsoleCommand> list = new System.Collections.Generic.List`1<Engine.Console.ConsoleCommand>()

		    list..ctor()
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		    System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = Commands.FullCommands

		    System.Collections.Generic.SortedDictionary`2/ValueCollection<System.String,Engine.Console.ConsoleCommand> values = fullCommands.Values

		    System.Collections.Generic.SortedDictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		      = enumerator.
		      = enumerator.

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        Engine.Console.ConsoleCommand current = .Current

		        current.GetCategoryStrings(local4, local4) //(String& category, String& command)

		        [instruction error - managed method being called is null]

		        if (current != 0)

		            list.Add(current) //(T item)
		        endif
                
		        local4 += 1

		        .Dispose()

		        if (constant86 != 0)
                    goto INSN_1856CBC43
                endif

		        if (local4 == 0)
                    goto INSN_1856CB583
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1856CB583:
		        System.Int32 _size = list._size

		        System.String string = .ToString()

		        System.String string2 = System.String.Concat("^y", string, " Root Level Commands^0") //(String str0, String str1, String str2)

		        Engine.Console.StunConsole.Write(string2) //(String message)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_1856CB633
                endif

		        Engine.Console.Commands.ListCommand.WriteCommand(local3) //(ConsoleCommand command)

		        INSN_1856CB633:
		        local21 += 1

		        .Dispose()

		        if (constant109 != 0)
                    goto INSN_1856CBC4E
                endif

		        if (local21 == 0)
                    goto INSN_1856CB696
                endif
		        System.Int32 local33 = local21 - 1

		        INSN_1856CB696:
		        System.Collections.Generic.Dictionary`2<System.String,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Int32>()

		        dictionary..ctor()
		        System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary2 = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		        dictionary2..ctor()

		        Engine.Console.Commands.ListCommand.FindCategoryData(dictionary, dictionary2) //(Dictionary`2 categoryCounter, Dictionary`2 categoryNames)

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator3 = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current2 = enumerator3.current

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_1856CB940
                endif

		        Engine.Console.StunConsole.Write("") //(String message)
		        System.String[] local42 = new System.String[5]
		        local42[0] = "^y"
		        local42[1] = constant139
		        local42[2] = " ("

		        System.Int32 item = dictionary.Item

		        System.String string3 = .ToString()
		        local42[3] = string3
		        local42[4] = " commands)^0"

		        System.String string4 = System.String.Concat(local42) //(String[] values)

		        Engine.Console.StunConsole.Write(string4) //(String message)
		        ulong local49 = 0
		          = string4.

		        System.Boolean boolean4 = local49.TryGetValue(current2, local4) //(TKey key, TValue& value)
		        string  = boolean4 == False ? "No description available." : ""

		        Engine.Console.StunConsole.Write("No description available.") //(String message)

		        Engine.Console.Commands.ListCommand.WriteCategoryContents()

		        INSN_1856CB940:
		        local33 += 1

		        .Dispose()

		        if (constant170 != 0)
                    goto INSN_1856CBCB9
                endif

		        if (local33 == 0)
                    goto INSN_1856CB99A
                endif
		        System.Int32 local55 = local33 - 1

		        if ( == 616)
                    goto INSN_1856CBBA7
                endif
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.String,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.String,System.Int32>()

		    dictionary3..ctor()
		    System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary4 = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		    dictionary4..ctor()

		    Engine.Console.Commands.ListCommand.FindCategoryData(dictionary3, dictionary4) //(Dictionary`2 categoryCounter, Dictionary`2 categoryNames)

		    System.String string5 = argumentString.ToLowerInvariant()
		    throw new System.NullReferenceException()

		    if (local61 == 0)
                goto INSN_1856CBBF0
            endif

		    System.String string6 = argumentString.ToLowerInvariant()

		    System.String item2 = dictionary4.Item

		    System.String string7 = System.String.Concat("^y-- Listing Commands for Category '", item2, "' -- ^0") //(String str0, String str1, String str2)

		    Engine.Console.StunConsole.Write(string7) //(String message)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		    System.Collections.Generic.Dictionary`2<System.String,System.String> categoryDescriptions = Commands2.CategoryDescriptions

		    System.String string8 = argumentString.ToLowerInvariant()

		    System.Boolean boolean5 = categoryDescriptions.TryGetValue(string8, local4) //(TKey key, TValue& value)
		    string  = boolean5 == False ? "No description available." : ""

		    Engine.Console.StunConsole.Write("") //(String message)

		    Engine.Console.StunConsole.Write(local73) //(String message)

		    System.String string9 = argumentString.ToLowerInvariant()

		    System.Int32 item3 = dictionary3.Item

		    System.String string10 = .ToString()

		    System.String string11 = System.String.Concat(string10, " Commands:") //(String str0, String str1)

		    Engine.Console.StunConsole.Write(string11) //(String message)

		    Engine.Console.Commands.ListCommand.WriteCategoryContents(argumentString) //(String category)

		    INSN_1856CBBA7:

		    Engine.Console.StunConsole.Write("-- End of Command List -- ") //(String message)
		    return

		    INSN_1856CBBF0:

		    System.String string12 = System.String.Concat("^rERROR>^0 Specified command category '", argumentString, "' not found. ") //(String str0, String str1, String str2)
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1856CBC43:

		    INSN_1856CBC4E:
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1856CBCB9:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ListCommand
	static System.Void WriteCategoryContents(System.String category)
		ulong local2 = 0
		ulong local3 = 0
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = Commands.FullCommands

		System.Collections.Generic.SortedDictionary`2/ValueCollection<System.String,Engine.Console.ConsoleCommand> values = fullCommands.Values

		System.Collections.Generic.SortedDictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Engine.Console.ConsoleCommand current = .Current

		    current.GetCategoryStrings(local3, local3) //(String& category, String& command)

		    [instruction error - managed method being called is null]

		    if (current == 0)

		        System.String string = local3.ToLowerInvariant()

		        System.String string2 = category.ToLowerInvariant()

		        System.Boolean boolean2 = System.String.op_Inequality(string, string2) //(String a, String b)

		        if (boolean2 == False)

		            Engine.Console.Commands.ListCommand.WriteCommand(current) //(ConsoleCommand command)
		        endif
                

		        .Dispose()

		        if (local21 != 0)
                    goto INSN_1856CC310
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1856CC310:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ListCommand
	static System.Void WriteCommand(Engine.Console.ConsoleCommand command)
		ulong local1 = 0

		command.GetCategoryStrings(local1, local1) //(String& category, String& command)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = command.Arguments

		System.Int32 count = arguments.Count

		if (count > 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments2 = command.Arguments

		    System.Int32 count2 = arguments2.Count

		    if (local1 < count2)

		        if (local1 == 0)

		            System.String string = System.String.Concat(local1, " (") //(String str0, String str1)
		        else
		        endif
                
		        System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments3 = command.Arguments

		        Engine.Console.ConsoleCommand/Argument item = arguments3.Item
		        System.String argumentName = item.ArgumentName

		        System.String string2 = System.String.Concat(local1, argumentName) //(String str0, String str1)
		        System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments4 = command.Arguments

		        System.Int32 count3 = arguments4.Count

		        if (local1 != count3)
                    goto INSN_1856CC4A8
                endif

		        INSN_1856CC4A8:

		        System.String string3 = System.String.Concat(string2, ")") //(String str0, String str1)
		        local1 += 1
		    endif
            

		    System.String string4 = System.String.Concat("- ", local1) //(String str0, String str1)

		    Engine.Console.StunConsole.Write(string4) //(String message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ListCommand
	static System.Void FindCategoryData(System.Collections.Generic.Dictionary`2<System.String,System.Int32> categoryCounter, System.Collections.Generic.Dictionary`2<System.String,System.String> categoryNames)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = Commands.FullCommands

		System.Collections.Generic.SortedDictionary`2/ValueCollection<System.String,Engine.Console.ConsoleCommand> values = fullCommands.Values

		System.Collections.Generic.SortedDictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Engine.Console.ConsoleCommand current = .Current

		    current.GetCategoryStrings(local3, local3) //(String& category, String& command)

		    [instruction error - managed method being called is null]

		    if (current == 0)

		        System.String string = local3.ToLowerInvariant()
		        throw new System.NullReferenceException()

		        if (local16 == 0)
                    goto INSN_1856CBFA6
                endif

		        System.String string2 = local3.ToLowerInvariant()

		        System.Int32 item = categoryCounter.Item
		        System.Int32 local20 = item + 1
		        throw new System.NullReferenceException()

		        INSN_1856CBFA6:

		        System.String string3 = categoryCounter.ToLowerInvariant()
		        throw new System.NullReferenceException()

		        System.String string4 = local3.ToLowerInvariant()
		        throw new System.NullReferenceException()
		    endif
            

		    .Dispose()

		    if (local28 != 0)
                goto INSN_1856CC072
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1856CC072:


