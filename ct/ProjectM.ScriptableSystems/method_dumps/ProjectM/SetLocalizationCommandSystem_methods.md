Type: SetLocalizationCommandSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem
	System.Void OnCreateConsoleCommands()
		System.Action`1<System.String> action = new System.Action`1<System.String>()

		action..ctor(this, {'SetLocalizationLanguage' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Engine.Console.DefaultConsoleCommand defaultConsoleCommand = base.RegisterCommand("localization", "Set localization language", action) //(String command, String commandDescription, Delegate commandDelegate)

		defaultConsoleCommand.SetArgumentInfo()
		System.Action`1<Engine.Console.ArgumentSuggestionCollection> <>9__1_0 = ProjectM.SetLocalizationCommandSystem/<>c.<>9__1_0

		if (<>9__1_0 == 0)
		    ProjectM.SetLocalizationCommandSystem/<>c <>c = ProjectM.SetLocalizationCommandSystem/<>c.<>9
		    System.Action`1<Engine.Console.ArgumentSuggestionCollection> action2 = new System.Action`1<Engine.Console.ArgumentSuggestionCollection>()

		    action2..ctor(<>c, {'<OnCreateConsoleCommands>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.SetLocalizationCommandSystem/<>c.<>9 = action2
		endif
        
		ulong local13 = 0

		defaultConsoleCommand.SetCustomArgumentHandling_Dynamic(local13, <>9__1_0) //(Int32 argumentID, Action`1 getArgumentSuggestions)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem
	System.Boolean Allowed()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem
	System.Void SetLocalizationLanguage(System.String language)

		StunLocalization.Localization.LoadLanguage(language) //(String language)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetLocalizationCommandSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


