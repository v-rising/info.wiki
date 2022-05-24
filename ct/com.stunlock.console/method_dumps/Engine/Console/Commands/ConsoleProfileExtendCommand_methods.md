Type: ConsoleProfileExtendCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileExtendCommand
	System.Void .ctor()

		base..ctor("Console.ExtendProfile", "", 1) //(String command, String description, Int32 argumentCount)

		base.SetArgumentInfo()
		this.<Description>k__BackingField = "Extends the current profile with the specified base profile.
        Extended profiles prioritize all bindings/aliases from themselves over the base profile."



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileExtendCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)

		if (constant10 == 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		ProfileData.SetProfileToExtend(argumentString) //(String otherProfileName)
		return
		throw new System.NullReferenceException()


