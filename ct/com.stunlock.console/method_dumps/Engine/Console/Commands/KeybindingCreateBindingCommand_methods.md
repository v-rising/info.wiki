Type: KeybindingCreateBindingCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingCreateBindingCommand
	System.Void .ctor(System.String commandString, System.Boolean temporaryBindings)
		System.Int32 2 = 2

		base..ctor(commandString, 2) //(String command, Int32 argumentCount)
		this._TemporaryBindings = temporaryBindings
		ulong local5 = 0

		base.SetArgumentInfo()
		System.Int32 1 = 1

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Create a key binding for a command. Example: Bind Shift+E List"
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()
		getArgumentSuggestionsDelegate.method_ptr = CustomArgumentSuggestionHandling
		getArgumentSuggestionsDelegate.m_target = this
		getArgumentSuggestionsDelegate.method = CustomArgumentSuggestionHandling
		System.Int32 1 = 1

		base.SetCustomArgumentHandling_DynamicFullyCustom(1, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingCreateBindingCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)
		ulong local4 = 0
		System.String currentArgumentInput = input.CurrentArgumentInput

		[instruction error - managed method being called is null]

		if ( == 0)
		    System.String currentArgumentInput2 = input.CurrentArgumentInput

		    Engine.Console.ISuggestionCollection autoCompletionSuggestion = Engine.Console.GameEngineImplementation.ConsoleUIHelper.GetAutoCompletionSuggestion(currentArgumentInput2, local4, local4, argumentSuggestionOffset, customArgumentDescription) //(String text, ConsoleCommand& selectedCommand, Argument& activeArgument, Int32& suggestionOffset, String& forcedDescription)
		else
		    argumentSuggestionOffset.m_value = local4
		    customArgumentDescription. = local4
		    ulong local10 = 0
		endif
        
		return local10



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingCreateBindingCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		if ("^0' is now inactive." == 0)
		    System.Int32 constant26 = 32

		    System.Int32 int32 = argumentString.IndexOf({'constant26' (constant value of type System.Char)}) //(Char value)

		    if (int32 != -1)
		        ulong local8 = 0

		        System.String string = argumentString.Substring(local8, int32) //(Int32 startIndex, Int32 length)
		        System.Int32 local10 = int32 + 1

		        System.String string2 = argumentString.Substring(local10) //(Int32 startIndex)
		    else
		    endif
            

		    if (constant35 != local3)
                goto INSN_1856C9A0D
            endif

		    INSN_1856C9A0D:
		    Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField
		    ulong local14 = 0

		    System.Boolean boolean = ProfileData.TryGetKeybinding(argumentString, local14, local3) //(String keybindString, Boolean includeParentKeybinds, IKeybinding& keybinding)

		    if (constant45 != local3)
                goto INSN_1856C9A73
            endif

		    INSN_1856C9A73:
		    Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData2 = Engine.Console.StunConsole.<ProfileData>k__BackingField

		    System.Boolean boolean2 = ProfileData2.TryGetKeybinding(argumentString, True, local3) //(String keybindString, Boolean includeParentKeybinds, IKeybinding& keybinding)

		    System.String string3 = .Trim()

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1856CA120
            endif
		    System.Boolean _TemporaryBindings = this._TemporaryBindings

		    Engine.Console.GameEngineImplementation.IKeybinding iKeybinding = string3.TryCreateKeybinding(argumentString, "", _TemporaryBindings, local23) //(String keybindingString, String scriptToRun, Boolean temporary, Boolean overrideExisting)

		    if (iKeybinding != 0)
                goto INSN_1856C9B63
            endif

		    INSN_1856C9B63:

		    if (this._TemporaryBindings != local3)
                goto INSN_1856C9E5E
            endif

		    if ( != local3)
                goto INSN_1856C9CA6
            endif

		    if ( == local3)
                goto INSN_1856C9E05
            endif
		    System.String[] local25 = new System.String[5]
		    local25[0] = "Inherited keybind '^y"
		    local25[1] = local25
		    local25[2] = " => "
		    local25[3] = local25

		    INSN_1856C9CA6:
		    System.String[] local27 = new System.String[5]
		    local27[0] = "Previous keybind '^y"
		    local27[1] = local27
		    local27[2] = " => "
		    local27[3] = local27
		    local27[4] = "^0' was unbound."

		    System.String string4 = System.String.Concat(local27) //(String[] values)

		    Engine.Console.StunConsole.Write(string4) //(String message)

		    INSN_1856C9E05:

		    System.String profileName = string4.ProfileName

		    System.String string5 = System.String.Concat("Successfully added keybinding to Profile: ^y", profileName, "^0") //(String str0, String str1, String str2)

		    INSN_1856C9E5E:

		    if ( != local3)
                goto INSN_1856C9F97
            endif

		    if ( == local3)
                goto INSN_1856CA0F6
            endif
		    System.String[] local37 = new System.String[5]
		    local37[0] = "Non-temporary keybind '^y"
		    local37[1] = local37
		    local37[2] = " => "
		    local37[3] = local37

		    INSN_1856C9F97:
		    System.String[] local39 = new System.String[5]
		    local39[0] = "Non-temporary keybind '^y"
		    local39[1] = local39
		    local39[2] = " => "
		    local39[3] = local39
		    local39[4] = "^0' was deactivated."

		    System.String string6 = System.String.Concat(local39) //(String[] values)

		    Engine.Console.StunConsole.Write(string6) //(String message)

		    INSN_1856CA0F6:

		    INSN_1856CA120:

		    if ( != local3)
                goto INSN_1856CA273
            endif

		    if ( != local3)
                goto INSN_1856CA149
            endif

		    System.String string7 = System.String.Concat(local39, " is not bound to anything.") //(String str0, String str1)

		    INSN_1856CA149:
		    System.String[] local46 = new System.String[5]
		    local46[0] = "'^yInherited bind "
		    local46[1] = local46
		    local46[2] = "^0' is bound to '^y"
		    local46[3] = local46
		    local46[4] = "^0'"

		    INSN_1856CA273:
		    System.String[] local48 = new System.String[5]

		    if ("'^y" == 0)
                goto INSN_1856CA2BB
            endif

		    if ("'^y" == 0)
                goto INSN_1856CA618
            endif

		    INSN_1856CA2BB:
		    local48[0] = "'^y"

		    if ("'^y" == 0)
                goto INSN_1856CA313
            endif

		    if ("'^y" == 0)
                goto INSN_1856CA638
            endif

		    INSN_1856CA313:
		    local48[1] = "'^y"

		    if ("^0' is bound to '^y" == 0)
                goto INSN_1856CA357
            endif

		    if ("^0' is bound to '^y" == 0)
                goto INSN_1856CA658
            endif

		    INSN_1856CA357:
		    local48[2] = "^0' is bound to '^y"

		    if ("^0' is bound to '^y" == 0)
                goto INSN_1856CA3AC
            endif

		    if ("^0' is bound to '^y" == 0)
                goto INSN_1856CA678
            endif

		    INSN_1856CA3AC:
		    local48[3] = "^0' is bound to '^y"

		    if ("^0'" == 0)
                goto INSN_1856CA3F0
            endif

		    if ("^0'" == 0)
                goto INSN_1856CA698
            endif

		    INSN_1856CA3F0:
		    local48[4] = "^0'"

		    System.String string8 = System.String.Concat(local48) //(String[] values)

		    Engine.Console.StunConsole.Write(string8) //(String message)
		    return
		endif
        

		Engine.Console.StunConsole.Write("^rERROR>^0 Syntax Error while Keybinding, please input both a ^yKeybinding^0 and a ^yCommand^0.") //(String message)
		return
		throw new System.IndexOutOfRangeException()


