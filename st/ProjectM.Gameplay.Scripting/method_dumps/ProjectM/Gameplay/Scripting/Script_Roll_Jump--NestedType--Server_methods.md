Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)

		ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer>()

		ProjectM.EntityInput input = .GetInput()
		System.Int32 8 = 8

		System.Boolean isInputPressed = .IsInputPressed(8) //(InputFlag flag)

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump/Server
	static System.Void AbilityCastUpdate(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastUpdateData& data)

		ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer>()

		if (component != 0)

		    ProjectM.EntityInput input = .GetInput()
		    System.Int32 8 = 8

		    System.Boolean isInputPressed = .IsInputPressed(8) //(InputFlag flag)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump/Server
	static System.Void AbilityCastEnded(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)

		ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Roll_Jump_DataServer>()

		if (component != 0)
		    System.Boolean local5 = component.InputIsPressed

		    game.ForceCastAbilityGroup()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump/Server
	System.Void .ctor()

		base..ctor()
		return


