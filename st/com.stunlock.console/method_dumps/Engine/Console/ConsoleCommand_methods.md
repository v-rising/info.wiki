Type: ConsoleCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.String get_Description()
		System.String Description = this.<Description>k__BackingField
		return Description



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void set_Description(System.String value)
		this.<Description>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Int32 get_ArgumentCount()
		System.Int32 _ArgumentCount = this._ArgumentCount
		return _ArgumentCount



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void set_ArgumentCount(System.Int32 value)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if (this._ArgumentCount != value)
		    this._ArgumentCount = value

		    if (value > 0)
		        System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments
		        throw new System.NullReferenceException()

		        if (local5 == 0)
		            System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments2 = this.Arguments
		            Engine.Console.ConsoleCommand/Argument argument = new Engine.Console.ConsoleCommand/Argument()

		            argument..ctor(this, local3, "Unnamed Argument", local8) //(ConsoleCommand parentCommand, Int32 argumentID, String argumentName, String argumentDescription)
		            throw new System.NullReferenceException()
		        endif
                
		        local3 += 1
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments3 = this.Arguments

		    System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,Engine.Console.ConsoleCommand/Argument> keys = arguments3.Keys

		    System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_182867FD5
            endif
		    System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments4 = this.Arguments

		    System.Boolean boolean2 = arguments4.Remove(local2) //(TKey key)

		    INSN_182867FD5:

		    .Dispose()

		    if (local17 != 0)
                goto INSN_18286802B
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18286802B:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void SetArgumentInfo(System.Int32 argumentID, System.String argumentName, System.String argumentDescription, System.Boolean autoAdjustArgumentCase, Engine.Console.SuggestionFilter suggestionFiltering, Engine.Console.SuggestionSorter suggestionSorting)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)
		    local8.m_value = argumentName
		    local8.m_value = argumentDescription
		    local8. = 0
		    local8. = 0
		    local8. = 0
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void SetCustomArgumentHandling_DynamicFullyCustom(System.Int32 argumentID, Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestions)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)

		    local4.SetSuggestionHandling_DynamicFullyCustom(getArgumentSuggestions) //(GetArgumentSuggestionsDelegate getMethod)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void SetCustomArgumentHandling_Dynamic(System.Int32 argumentID, System.Action`1<Engine.Console.ArgumentSuggestionCollection> getArgumentSuggestions)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)

		    local4.SetSuggestionHandling_Dynamic(getArgumentSuggestions) //(Action`1 getMethod)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void SetCustomArgumentHandling_DelayedInitialization(System.Int32 argumentID, System.Action`1<Engine.Console.ArgumentSuggestionCollection> getArgumentSuggestions)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)

		    local4.SetSuggestionHandling_DelayedInitialization(getArgumentSuggestions) //(Action`1 getMethod)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void AddSuggestion(System.Int32 argumentIndex, System.String argumentSuggestion)
		ulong local3 = 0

		this.AddSuggestion(argumentIndex, argumentSuggestion, local3) //(Int32 argumentIndex, String argumentSuggestion, String customArgumentDescription)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void AddSuggestion(System.Int32 argumentIndex, System.String argumentSuggestion, System.String customArgumentDescription)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)

		    if ( != 0)
                goto INSN_182866EB9
            endif
		      = local5.
		      = argumentIndex.
		      = argumentIndex.

		    arguments.AddSuggestion()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_182866EB9:
		System.String[] local9 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.String string = local17.ToString()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string2 = System.String.Concat(local9) //(String[] values)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void RemoveSuggestion(System.String argumentSuggestion)
		ulong local3 = 0

		this.RemoveSuggestion(local3, argumentSuggestion) //(Int32 argumentIndex, String argumentSuggestion)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void RemoveSuggestion(System.Int32 argumentIndex, System.String argumentSuggestion)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)

		    if ( != 0)
                goto INSN_1828675BF
            endif
		      = local4.
		    System.Int32[] buckets = arguments.buckets

		    buckets.RemoveSuggestion(argumentSuggestion) //(String suggestion)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1828675BF:
		System.String[] local9 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.String string = local17.ToString()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string2 = System.String.Concat(local9) //(String[] values)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void ClearSuggestions(System.Int32 argumentIndex)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		System.Boolean boolean = arguments.TryGetValue()

		if (boolean != False)
		      = local3.
		    System.Int32[] buckets = arguments.buckets

		    buckets.ClearSuggestions()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void GetCategoryStrings(System.String& category, System.String& command)
		System.String command = this.Command

		if (command != 0)

		    System.Boolean boolean = command.Contains(".") //(String value)

		    if (boolean != False)
		        System.String command2 = this.Command

		        System.Int32 int32 = command2.IndexOf({'46' (constant value of type System.Char)}) //(Char value)
		        System.String command3 = this.Command
		        ulong local11 = 0

		        System.String string = command3.Substring(local11, int32) //(Int32 startIndex, Int32 length)
		        category. = string
		        System.String command4 = this.Command
		        System.Int32 local14 = int32 + 1

		        System.String string2 = command4.Substring(local14) //(Int32 startIndex)
		        command. = string2
		    endif
            
		    category. = ""
		    System.String command5 = this.Command
		    command. = command5
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void .ctor(System.String command, System.Int32 argumentCount)

		this..ctor(command, "", argumentCount) //(String command, String description, Int32 argumentCount)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Void .ctor(System.String command, System.String description, System.Int32 argumentCount)
		System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument>()

		dictionary..ctor()
		this.Arguments = dictionary
		ulong local5 = 0

		base.FieldGetter(local5, description, argumentCount) //(String typeName, String fieldName, Object& val)
		this.Command = command

		System.String string = command.ToLowerInvariant()
		this.CommandLowerInvariant = string
		this.<Description>k__BackingField = description

		this.ArgumentCount = argumentCount
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	Engine.Console.ISuggestionCollection GetArgumentSuggestions(System.String fullArgumentString, System.String& customDefaultDescription, Engine.Console.ConsoleCommand/Argument& activeArgument, System.Int32& argumentSuggestionOffset)
		ulong local5 = 0
		customDefaultDescription. = local5

		Engine.Console.ConsoleCommand/UserTextInput userTextInput = .ParseUserTextInput()
		System.String currentArgumentInput = userTextInput.CurrentArgumentInput
		System.String currentArgumentInput2 = userTextInput.CurrentArgumentInput

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,TValue> keys = .Keys

		System.Int32 int32 = System.Linq.Enumerable.Last<System.Int32>(keys) //(IEnumerable`1 source)
		activeArgument. = fullArgumentString

		if (constant13 != local5)

		    Engine.Console.ISuggestionCollection argumentSuggestions = fullArgumentString.GetArgumentSuggestions()
		    return argumentSuggestions
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	Engine.Console.ConsoleCommand/UserTextInput ParseUserTextInput(System.String fullArgumentString, System.Boolean trimEndSpace)
		ulong local3 = 0

		System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = fullArgumentString.SplitFullArgumentString()

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,System.String> values = dictionary.Values

		System.String string = System.Linq.Enumerable.Last<System.String>(values) //(IEnumerable`1 source)

		System.Int32 count = dictionary.Count
		  = fullArgumentString.
		System.Int32 local10 = count - 1

		System.Boolean boolean = dictionary.TryGetValue()
		this. = fullArgumentString
		this._ArgumentCount = string
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.Collections.Generic.Dictionary`2<System.Int32,System.String> SplitFullArgumentString(System.String fullArgumentString, System.Boolean trimEndSpace)
		System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.String>()

		dictionary..ctor()
		System.Int64 local4 = 32

		if (trimEndSpace != False)
		    System.Char[] local5 = new System.Char[0]
		    local5[0] = local4

		    System.String string = fullArgumentString.TrimEnd(local5) //(Char[] trimChars)
		endif
        
		System.Int32 _ArgumentCount = this._ArgumentCount
		ulong local9 = 0
		ulong local10 = 0

		if (_ArgumentCount <= 0)
            goto INSN_182867BA5
        endif

		System.Boolean boolean = fullArgumentString.StartsWith(""") //(String value)

		if (boolean == False)

		    System.Int32 int32 = fullArgumentString.IndexOf(local4) //(Char value)
		else
		    System.Int64 local16 = 1

		    System.Int32 int322 = fullArgumentString.IndexOf(""", local16) //(String value, Int32 startIndex)

		    if (int322 == -1)
                goto INSN_182867BA5
            endif

		    System.Int32 int323 = fullArgumentString.IndexOf(local4, int322) //(Char value, Int32 startIndex)
		endif
        

		if (int323 == -1)
            goto INSN_182867BA5
        endif
		int322 -= local16

		System.String string2 = fullArgumentString.Substring(local16, int322) //(Int32 startIndex, Int32 length)
		throw new System.NullReferenceException()
		local9 += 1
		System.Int32 local24 = int323 + 1
		local9 += int323

		System.String string3 = fullArgumentString.Substring(local24) //(Int32 startIndex)
		local10 += 1
		System.Int32 _ArgumentCount2 = this._ArgumentCount
		endwhile
    
		goto INSN_182867C51
    
		System.Int64 local29 = 1
		System.Char[] local30 = new System.Char[1]
		System.Int64 local31 = 34
		local30[0] = local31

		System.String string4 = string3.TrimStart(local30) //(Char[] trimChars)
		System.Char[] local34 = new System.Char[local30]
		local34[0] = local31

		System.String string5 = string4.TrimEnd(local34) //(Char[] trimChars)
		throw new System.NullReferenceException()
		return dictionary

		INSN_182867C51:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.String Engine.Console.IConsoleSuggestion.get_SuggestionText()
		System.String command = this.Command
		return command



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.String Engine.Console.IConsoleSuggestion.get_SuggestionTextLowerInvariant()
		System.String commandLowerInvariant = this.CommandLowerInvariant
		return commandLowerInvariant



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	System.String Engine.Console.IConsoleSuggestion.get_SuggestionDescription()
		System.String Description = this.<Description>k__BackingField
		return Description



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand
	Engine.Console.ConsoleCommand Engine.Console.IConsoleSuggestion.get_BoundCommand()
		return this


