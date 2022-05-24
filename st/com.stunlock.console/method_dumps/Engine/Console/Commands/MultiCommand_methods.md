Type: MultiCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.MultiCommand
	System.Void .ctor()
		System.Int32 1 = 1

		base..ctor("Console.MultiCommand", 1) //(String command, Int32 argumentCount)
		ulong local2 = 0

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Executes multiple commands separated by the semicolon (;) character."
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()
		getArgumentSuggestionsDelegate.method_ptr = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.method = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.m_target = this
		ulong local8 = 0

		base.SetCustomArgumentHandling_DynamicFullyCustom(local8, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.MultiCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		System.String currentArgumentInput = input.CurrentArgumentInput
		ulong local5 = 0
		System.Int32 constant5 = 59

		System.Int32 int32 = currentArgumentInput.LastIndexOf({'constant5' (constant value of type System.Char)}) //(Char value)

		if (int32 != -1)
		    System.String currentArgumentInput2 = input.CurrentArgumentInput
		    System.Int32 local9 = int32 + 1
		    ulong local11 = 0

		    System.String string = currentArgumentInput2.Substring(local11, local9) //(Int32 startIndex, Int32 length)
		    System.String currentArgumentInput3 = input.CurrentArgumentInput

		    System.String string2 = currentArgumentInput3.Substring(local9) //(Int32 startIndex)
		else
		    System.String currentArgumentInput4 = input.CurrentArgumentInput
		endif
        

		System.String string3 = currentArgumentInput4.Trim()

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183DE6117
        endif

		Engine.Console.ISuggestionCollection autoCompletionSuggestion = Engine.Console.GameEngineImplementation.ConsoleUIHelper.GetAutoCompletionSuggestion(string3, local5, local5, argumentSuggestionOffset, customArgumentDescription) //(String text, ConsoleCommand& selectedCommand, Argument& activeArgument, Int32& suggestionOffset, String& forcedDescription)
		return autoCompletionSuggestion

		INSN_183DE6117:
		argumentSuggestionOffset.m_value = autoCompletionSuggestion
		customArgumentDescription. = local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.MultiCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)

		System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = base.SplitFullArgumentString(argumentString, True) //(String fullArgumentString, Boolean trimEndSpace)

		System.Int32 count = dictionary.Count

		if (count == 1)

		    System.Collections.Generic.KeyValuePair`2<System.Int32,System.String> keyValuePair = System.Linq.Enumerable.ElementAt<System.Collections.Generic.KeyValuePair`2<System.Int32,System.String>>()

		    System.String[] stringArray = Engine.Console.Commands.MultiCommand.SplitCommands()
		    ulong local10 = 0
		    System.Int32 length = stringArray.Length

		    if (local10 >= length)
                goto INSN_183DE6295
            endif
		    System.String string = stringArray[local10]

		    local10.TryCommand(string, True) //(String text, Boolean showInConsole)
		    local10 += 1
		endif
        

		Engine.Console.StunConsole.Write("^rERROR>^0 Insufficient amount of arguments supplied to execute Console.Alias. Please input both an ^yAlias^0 and a ^yCommand^0 to execute.") //(String message)

		INSN_183DE6295:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.MultiCommand
	static System.String[] SplitCommands(System.String multiCommandString)
		System.String[] local1 = new System.String[1]

		if (";" != 0)

		    if (local1 == 0)
                goto INSN_183DE6453
            endif
		endif
        
		local1[0] = ";"
		System.Int32 1 = 1

		System.String[] stringArray = multiCommandString.Split(local1, 1) //(String[] separator, StringSplitOptions options)
		ulong local4 = 0
		System.Int32 32 = 32
		System.Int32 length = stringArray.Length

		if (local4 >= length)
            goto INSN_183DE6430
        endif
		System.String string = stringArray[local4]
		System.Char[] local7 = new System.Char[1]
		local7[0] = 32

		System.String string2 = string.TrimStart(local7) //(Char[] trimChars)

		if (string2 == 0)
            goto INSN_183DE6412
        endif

		if (string2 == 0)
            goto INSN_183DE6473
        endif

		INSN_183DE6412:
		local4 += 1

		INSN_183DE6430:
		return stringArray
		throw new System.NullReferenceException()

		INSN_183DE6453:

		INSN_183DE6473:


