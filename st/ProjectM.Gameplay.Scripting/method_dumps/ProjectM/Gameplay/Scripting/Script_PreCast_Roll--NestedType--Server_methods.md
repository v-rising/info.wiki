Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_Roll/Server
	static System.Void AbilityCastStarted(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastStartedData& data)

		ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer>()

		ProjectM.EntityInput input = .GetInput()
		System.Int32 8 = 8

		System.Boolean isInputPressed = .IsInputPressed(8) //(InputFlag flag)

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		ulong local25 = 0

		scheduledFunctionDelegate..ctor(local25, {'TryTriggerJump' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		game.ScheduleFunction()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_Roll/Server
	static System.Void AbilityCastUpdate(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastUpdateData& data)

		ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_Roll/Server
	static System.Void TryTriggerJump(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PreCast_Roll_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.EntityInput input = .GetInput()
		System.Int32 8 = 8

		System.Boolean isInputPressed = .IsInputPressed(8) //(InputFlag flag)

		if (isInputPressed != False)

		    Unity.Entities.Entity owner2 = game.GetOwner()

		    game.ForceCastAbilityGroup()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PreCast_Roll/Server
	System.Void .ctor()

		base..ctor()
		return


