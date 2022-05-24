Type: KeybindingClearTempBindingsCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingClearTempBindingsCommand
	System.Void .ctor()
		ulong local2 = 0

		base..ctor("Console.ClearTempBindings", local2) //(String command, Int32 argumentCount)
		this.<Description>k__BackingField = "Clears out all existing temporary keybindings."



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.KeybindingClearTempBindingsCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)

		if (constant10 == 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		ProfileData.ClearTemporaryKeybindings()
		return
		throw new System.NullReferenceException()


