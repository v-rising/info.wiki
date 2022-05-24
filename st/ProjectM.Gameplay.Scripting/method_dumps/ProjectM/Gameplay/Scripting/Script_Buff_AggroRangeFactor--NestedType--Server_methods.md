Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local3 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		System.Boolean boolean = game.TryGetRequiredComponent<ProjectM.Aggroable>()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared>()

		    System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		      = component2.

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared>()

		    game.SetComponentImmediate<ProjectM.Aggroable>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared>()

		if (component != 0)

		    ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared>()

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor_DataShared>()

		    game.SetComponentImmediate<ProjectM.Aggroable>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_AggroRangeFactor/Server
	System.Void .ctor()

		base..ctor()
		return


