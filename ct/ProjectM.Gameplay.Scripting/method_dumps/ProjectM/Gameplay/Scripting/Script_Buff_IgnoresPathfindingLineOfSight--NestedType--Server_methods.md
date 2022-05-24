Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight_DataServer>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight_DataServer>()

		if (component2 != 0)

		    System.Boolean boolean = game.ApplyModification<System.Boolean, ProjectM.ModifiableBool>()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight_DataServer>()

		    game.SetComponentImmediate<ProjectM.MiscAiGameplayData>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight_DataServer>()
		ProjectM.ModificationId local4 = component.ModId

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.MiscAiGameplayData>()

		if (component2 != 0)
		    System.Int32 local8 = local4.Id

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableBool>()

		    game.SetComponentImmediate<ProjectM.MiscAiGameplayData>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_IgnoresPathfindingLineOfSight/Server
	System.Void .ctor()

		base..ctor()
		return


