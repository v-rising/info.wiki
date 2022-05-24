Type: CopyCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.CopyCommand
	System.Void .ctor(System.Action`1<System.String> copyToClipboard)

		base..ctor("Copy", "", 1) //(String command, String description, Int32 argumentCount)
		this._CopyToClipboard = copyToClipboard

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Copies the output of the sub command."
		Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getArgumentSuggestionsDelegate = new Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate()

		getArgumentSuggestionsDelegate..ctor(this, {'CustomArgumentSuggestionHandling' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local11 = 0

		base.SetCustomArgumentHandling_DynamicFullyCustom(local11, getArgumentSuggestionsDelegate) //(Int32 argumentID, GetArgumentSuggestionsDelegate getArgumentSuggestions)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.CopyCommand
	Engine.Console.ISuggestionCollection CustomArgumentSuggestionHandling(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& argumentSuggestionOffset)

		Engine.Console.ISuggestionCollection autoCompletionSuggestion = Engine.Console.GameEngineImplementation.ConsoleUIHelper.GetAutoCompletionSuggestion()
		return autoCompletionSuggestion



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.CopyCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		Engine.Console.Commands.CopyCommand/<>c__DisplayClass3_0 enumeratorInstance = new Engine.Console.Commands.CopyCommand/<>c__DisplayClass3_0()

		enumeratorInstance..ctor()
		enumeratorInstance.output = ""

		Engine.Console.StunConsole.Write("^y[Copy Command Output Start]") //(String message)
		Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate consoleLineWrittenDelegate = new Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate()

		consoleLineWrittenDelegate..ctor(enumeratorInstance, {'<ExecuteCommand>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField
		Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate onConsoleLineWritten = UI.OnConsoleLineWritten

		System.Delegate delegate = System.Delegate.Combine(onConsoleLineWritten, consoleLineWrittenDelegate) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840BD344
            endif
		endif
        

		if (delegate == onConsoleLineWritten)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand(argumentString, True) //(String text, Boolean showInConsole)
		    Engine.Console.PublicInterface.ConsoleUIHandler UI2 = Engine.Console.StunConsole.<UI>k__BackingField
		    Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate onConsoleLineWritten2 = UI2.OnConsoleLineWritten

		    System.Delegate delegate2 = System.Delegate.Remove(onConsoleLineWritten2, consoleLineWrittenDelegate) //(Delegate source, Delegate value)

		    if (delegate2 == 0)
                goto INSN_1840BD233
            endif

		    if (delegate2 == 0)
                goto INSN_1840BD338
            endif

		    INSN_1840BD233:

		    if (delegate2 != onConsoleLineWritten2)
                goto INSN_1840BD204
            endif

		    Engine.Console.StunConsole.Write("^y[Copy Command Output End]") //(String message)
		    System.Char[] local21 = new System.Char[2]
		    local21[0] = 13
		    local21[0] = 10

		    System.String string = delegate2.TrimEnd(local21) //(Char[] trimChars)
		    System.Action`1<System.String> _CopyToClipboard = this._CopyToClipboard

		    if (_CopyToClipboard == 0)
                goto INSN_1840BD2E4
            endif

		    _CopyToClipboard.Invoke()
		    return

		    INSN_1840BD2E4:

		    Engine.Console.StunConsole.Write("Copy command is not properly initialized. Running command either way without copying data.") //(String message)
		    throw new System.NullReferenceException()

		    INSN_1840BD344:


