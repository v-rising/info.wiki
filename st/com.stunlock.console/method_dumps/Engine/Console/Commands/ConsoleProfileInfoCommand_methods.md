Type: ConsoleProfileInfoCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileInfoCommand
	System.Void .ctor()
		ulong local1 = 0

		base..ctor("Console.ProfileInfo", "", local1) //(String command, String description, Int32 argumentCount)
		this.<Description>k__BackingField = "Display info about the current console profile."



	Generated Pseudocode:

	Declaring Type: Engine.Console.Commands.ConsoleProfileInfoCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField
		Engine.Console.ConsoleProfile _ActiveProfile = ProfileData._ActiveProfile

		if (_ActiveProfile != 0)

		    _ActiveProfile.PrintProfileInfo()
		    return
		endif
        
		return
		throw new System.NullReferenceException()


