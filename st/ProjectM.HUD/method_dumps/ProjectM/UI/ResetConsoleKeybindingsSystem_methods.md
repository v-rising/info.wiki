Type: ResetConsoleKeybindingsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResetConsoleKeybindingsSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, "-console") //(IEnumerable`1 source, TSource value)
		this._ForceConsoleEnabled = boolean
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResetConsoleKeybindingsSystem
	System.Void OnUpdate()
		ulong local1 = 0
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General

		if (general.EnableConsole == False)
		endif
        
		System.Boolean local6 = 1 != 0
		UI._EnableKeybindingUpdates = local6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResetConsoleKeybindingsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResetConsoleKeybindingsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


