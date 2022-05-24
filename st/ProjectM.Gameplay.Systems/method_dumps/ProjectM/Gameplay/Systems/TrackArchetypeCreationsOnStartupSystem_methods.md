Type: TrackArchetypeCreationsOnStartupSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TrackArchetypeCreationsOnStartupSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TrackArchetypeCreationsOnStartupSystem
	System.Void OnUpdate()
		ulong local2 = 0

		base.Enabled = local2
		ulong local3 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		if (serverHostSettings.TrackArchetypeCreationsOnStartup != False)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		    Commands.TryCommand("archetypecreationtracking_start server", True) //(String text, Boolean showInConsole)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TrackArchetypeCreationsOnStartupSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TrackArchetypeCreationsOnStartupSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


