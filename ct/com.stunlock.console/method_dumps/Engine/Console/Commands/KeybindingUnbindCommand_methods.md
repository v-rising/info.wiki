Type: KeybindingUnbindCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingUnbindCommand
	System.Void .ctor()
		System.Int32 1 = 1

		base..ctor("Console.Unbind", 1) //(String command, Int32 argumentCount)
		ulong local2 = 0

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Delete target keybinding."
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()
		getArgumentSuggestionsDelegate.method_ptr = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.method = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.m_target = this
		ulong local8 = 0

		base.SetCustomArgumentHandling_DynamicFullyCustom(local8, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingUnbindCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.String currentArgumentInput = input.CurrentArgumentInput
		Engine.Console.SuggestionCollection suggestionCollection = new Engine.Console.SuggestionCollection()
		ulong local9 = 0
		System.Int32 2 = 2

		suggestionCollection..ctor(currentArgumentInput, 2, local9) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		argumentSuggestionOffset.m_value = local5
		customArgumentDescription. = local5
		System.String currentArgumentInput2 = input.CurrentArgumentInput

		System.String string = currentArgumentInput2.ToLowerInvariant()

		if (constant19 == local5)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		Engine.Console.KeybindingEnumerator activeKeybindingsEnumerator = .GetActiveKeybindingsEnumerator()
		System.Int32 index = activeKeybindingsEnumerator._CurrentEnumerator.index

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1856CAE1B
        endif

		if (local5 >= local22)
            goto INSN_1856CACFB
        endif
		local5 += local5
		local5 += 1

		INSN_1856CACFB:
		  = local5.

		System.String string2 = local5.ToLowerInvariant()

		System.Boolean boolean2 = string2.StartsWith(string) //(String value)

		if (boolean2 == False)
            goto INSN_1856CAC80
        endif

		System.String string3 = System.String.Concat()
		ulong local32 = 0

		..ctor()

		suggestionCollection.AddSuggestion()
		string3 += string3
		string3 += constant37

		INSN_1856CAE1B:

		if (local34 != 0)
            goto INSN_1856CAE77
        endif
		return suggestionCollection
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1856CAE77:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingUnbindCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)

		if (constant10 == 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		System.String string = argumentString.Trim()

		ProfileData.TryRemoveKeybinding(string) //(String keybindingString)
		return
		throw new System.NullReferenceException()


