Type: CreateAliasCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.CreateAliasCommand
	System.Void .ctor()
		ulong local1 = 0
		System.Int32 2 = 2

		base..ctor("Console.Alias", "", 2) //(String command, String description, Int32 argumentCount)

		base.SetArgumentInfo()
		System.Int32 1 = 1

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Creates a custom alias for a console command."
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()

		getArgumentSuggestionsDelegate..ctor(this, {'CustomArgumentSuggestionHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Int32 1 = 1

		base.SetCustomArgumentHandling_DynamicFullyCustom(1, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.CreateAliasCommand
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
        

		[instruction error - managed method being called is null]

		if (int32 != 0)
            goto INSN_182880504
        endif

		Engine.Console.ISuggestionCollection autoCompletionSuggestion = Engine.Console.GameEngineImplementation.ConsoleUIHelper.GetAutoCompletionSuggestion(currentArgumentInput4, local5, local5, argumentSuggestionOffset, customArgumentDescription) //(String text, ConsoleCommand& selectedCommand, Argument& activeArgument, Int32& suggestionOffset, String& forcedDescription)
		return autoCompletionSuggestion

		INSN_182880504:
		argumentSuggestionOffset.m_value = autoCompletionSuggestion
		customArgumentDescription. = local5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.CreateAliasCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)

		System.Collections.Generic.Dictionary`2<System.Int32,System.String> dictionary = base.SplitFullArgumentString(argumentString, True) //(String fullArgumentString, Boolean trimEndSpace)

		System.Int32 count = dictionary.Count

		if (count == 2)

		    System.Collections.Generic.KeyValuePair`2<System.Int32,System.String> keyValuePair = System.Linq.Enumerable.ElementAt<System.Collections.Generic.KeyValuePair`2<System.Int32,System.String>>()

		    System.Collections.Generic.KeyValuePair`2<System.Int32,System.String> keyValuePair2 = System.Linq.Enumerable.ElementAt<System.Collections.Generic.KeyValuePair`2<System.Int32,System.String>>()

		    System.String string = .Trim()

		    [instruction error - managed method being called is null]

		    if (string != 0)

		        Engine.Console.StunConsole.Write("^rERROR>^0 Insufficient amount of arguments supplied to execute Console.Alias. Please input both an ^yAlias^0 and a Command^0 to execute.") //(String message)
		    endif
            
		    Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField
		    Engine.Console.ConsoleProfile _ActiveProfile = ProfileData._ActiveProfile

		    if (_ActiveProfile == 0)
                goto INSN_1828808C3
            endif

		    Engine.Console.ConsoleAlias consoleAlias = _ActiveProfile.TryCreateAlias()

		    if (consoleAlias == 0)
                goto INSN_1828808C3
            endif
		    System.String[] local18 = new System.String[5]

		    if ("The alias: ^y" == 0)
                goto INSN_182880786
            endif

		    if ("The alias: ^y" == 0)
                goto INSN_182880902
            endif

		    INSN_182880786:
		    local18[0] = "The alias: ^y"

		    if ("The alias: ^y" == 0)
                goto INSN_182880922
            endif
		    local18[1] = 

		    if ("^0 => ^y" == 0)
                goto INSN_1828807FB
            endif

		    if ("^0 => ^y" == 0)
                goto INSN_182880942
            endif

		    INSN_1828807FB:
		    local18[2] = "^0 => ^y"

		    if (constant50 == 0)
                goto INSN_182880831
            endif

		    if ("^0 => ^y" == 0)
                goto INSN_182880962
            endif

		    INSN_182880831:
		    local18[3] = constant50

		    if ("^0 was successfully created." == 0)
                goto INSN_182880875
            endif

		    if ("^0 was successfully created." == 0)
                goto INSN_182880982
            endif

		    INSN_182880875:
		    local18[4] = "^0 was successfully created."

		    System.String string2 = System.String.Concat(local18) //(String[] values)

		    Engine.Console.StunConsole.Write(string2) //(String message)

		    INSN_1828808C3:
		    return
		endif
        
		throw new System.NullReferenceException()

		INSN_182880902:

		INSN_182880922:

		INSN_182880942:

		INSN_182880962:

		INSN_182880982:


