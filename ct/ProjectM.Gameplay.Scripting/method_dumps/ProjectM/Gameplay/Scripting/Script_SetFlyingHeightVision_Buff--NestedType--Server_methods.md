Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		ulong local5 = 0

		scheduledFunctionDelegate..ctor(local5, {'ApplyFlyHeightVision' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		game.ScheduleFunction()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff/Server
	static System.Void ApplyFlyHeightVision(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant2 == 0)
		endif
        
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Vision>()

		if (local2 == 0)
            goto INSN_183784B6C
        endif

		game.SetComponentImmediate<ProjectM.Vision>()

		if (local2 == 0)
            goto INSN_183784B6C
        endif

		ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>()
		ulong local6 = 0

		System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		game.SetComponentImmediate<ProjectM.Vision>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>()

		INSN_183784B6C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Vision>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Vision>()

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>()
		        System.Boolean buffActive = component.BuffActive

		        if (buffActive != False)

		            System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		            game.SetComponentImmediate<ProjectM.Vision>()

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff/Server
	System.Void .ctor()

		base..ctor()
		return


