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
            
		    Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField
		    ulong local14 = 0

		    System.Boolean boolean = ProfileData.TryGetKeybinding(argumentString, local14, local3) //(String keybindString, Boolean includeParentKeybinds, IKeybinding& keybinding)
		    Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData2 = Engine.Console.StunConsole.<ProfileData>k__BackingField

		    System.Boolean boolean2 = ProfileData2.TryGetKeybinding(argumentString, True, local3) //(String keybindString, Boolean includeParentKeybinds, IKeybinding& keybinding)

		    System.String string3 = .Trim()

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183DE3430
            endif
		    System.Boolean _TemporaryBindings = this._TemporaryBindings

		    Engine.Console.GameEngineImplementation.IKeybinding iKeybinding = string3.TryCreateKeybinding(argumentString, "", _TemporaryBindings, local23) //(String keybindingString, String scriptToRun, Boolean temporary, Boolean overrideExisting)

		    if (iKeybinding != 0)
                goto INSN_183DE2E73
            endif

		    INSN_183DE2E73:

		    if (this._TemporaryBindings != local3)
                goto INSN_183DE316E
            endif

		    if ( != local3)
                goto INSN_183DE2FB6
            endif

		    if ( == local3)
                goto INSN_183DE3115
            endif
		    System.String[] local25 = new System.String[5]
		    local25[0] = "Inherited keybind '^y"
		    local25[1] = local25
		    local25[2] = " => "
		    local25[3] = local25

		    INSN_183DE2FB6:
		    System.String[] local27 = new System.String[5]
		    local27[0] = "Previous keybind '^y"
		    local27[1] = local27
		    local27[2] = " => "
		    local27[3] = local27
		    local27[4] = "^0' was unbound."

		    System.String string4 = System.String.Concat(local27) //(String[] values)

		    Engine.Console.StunConsole.Write(string4) //(String message)

		    INSN_183DE3115:

		    System.String profileName = string4.ProfileName

		    System.String string5 = System.String.Concat("Successfully added keybinding to Profile: ^y", profileName, "^0") //(String str0, String str1, String str2)

		    INSN_183DE316E:

		    if ( != local3)
                goto INSN_183DE32A7
            endif

		    if ( == local3)
                goto INSN_183DE3406
            endif
		    System.String[] local37 = new System.String[5]
		    local37[0] = "Non-temporary keybind '^y"
		    local37[1] = local37
		    local37[2] = " => "
		    local37[3] = local37

		    INSN_183DE32A7:
		    System.String[] local39 = new System.String[5]
		    local39[0] = "Non-temporary keybind '^y"
		    local39[1] = local39
		    local39[2] = " => "
		    local39[3] = local39
		    local39[4] = "^0' was deactivated."

		    System.String string6 = System.String.Concat(local39) //(String[] values)

		    Engine.Console.StunConsole.Write(string6) //(String message)

		    INSN_183DE3406:

		    INSN_183DE3430:

		    if ( != local3)
                goto INSN_183DE3583
            endif

		    if ( != local3)
                goto INSN_183DE3459
            endif

		    System.String string7 = System.String.Concat(local39, " is not bound to anything.") //(String str0, String str1)

		    INSN_183DE3459:
		    System.String[] local46 = new System.String[5]
		    local46[0] = "'^yInherited bind "
		    local46[1] = local46
		    local46[2] = "^0' is bound to '^y"
		    local46[3] = local46
		    local46[4] = "^0'"

		    INSN_183DE3583:
		    System.String[] local48 = new System.String[5]

		    if ("'^y" == 0)
                goto INSN_183DE35CB
            endif

		    if ("'^y" == 0)
                goto INSN_183DE3928
            endif

		    INSN_183DE35CB:
		    local48[0] = "'^y"

		    if ("'^y" == 0)
                goto INSN_183DE3623
            endif

		    if ("'^y" == 0)
                goto INSN_183DE3948
            endif

		    INSN_183DE3623:
		    local48[1] = "'^y"

		    if ("^0' is bound to '^y" == 0)
                goto INSN_183DE3667
            endif

		    if ("^0' is bound to '^y" == 0)
                goto INSN_183DE3968
            endif

		    INSN_183DE3667:
		    local48[2] = "^0' is bound to '^y"

		    if ("^0' is bound to '^y" == 0)
                goto INSN_183DE36BC
            endif

		    if ("^0' is bound to '^y" == 0)
                goto INSN_183DE3988
            endif

		    INSN_183DE36BC:
		    local48[3] = "^0' is bound to '^y"

		    if ("^0'" == 0)
                goto INSN_183DE3700
            endif

		    if ("^0'" == 0)
                goto INSN_183DE39A8
            endif

		    INSN_183DE3700:
		    local48[4] = "^0'"

		    System.String string8 = System.String.Concat(local48) //(String[] values)

		    Engine.Console.StunConsole.Write(string8) //(String message)
		    return
		endif
        

		Engine.Console.StunConsole.Write("^rERROR>^0 Syntax Error while Keybinding, please input both a ^yKeybinding^0 and a ^yCommand^0.") //(String message)
		return
		throw new System.IndexOutOfRangeException()


