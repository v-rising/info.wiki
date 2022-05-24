Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		System.Int32 80 = 80

		ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_Data component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_Data>()

		ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_State component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_State>()

		ProjectM.Buff component3 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_State>()

		if (component3 != 0)
		    ulong local9 = 0

		    if ( <= local9)
		    endif
            
		    ulong local10 = 0

		    System.Single single = local2.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Single single2 = local2.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Single single3 = local2.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Single single4 = local2.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Int32 int32 = local2.ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		      = int32.

		    game.SetComponentImmediate<ProjectM.GenericCombatMovementData>()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_State>()

		    ProjectM.AiMove_Server component4 = game.GetComponent<ProjectM.AiMove_Server>()

		    game.UpdateCircleDirectionAndDistance()

		    game.SetComponentImmediate<ProjectM.AiMove_Server>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_State component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff_State>()
		ProjectM.ModificationId movePatternModId = component.MovePatternModId

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		game.SetComponentImmediate<ProjectM.GenericCombatMovementData>()

		if (component2 != 0)

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		    System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		    System.Boolean boolean3 = game.RemoveModification<ProjectM.ModifiableFloat>()

		    System.Boolean boolean4 = game.RemoveModification<ProjectM.ModifiableFloat>()
		    System.Int32 local15 = movePatternModId.Id

		    System.Boolean boolean5 = game.RemoveModification<ProjectM.ModifiableInt>()

		    game.SetComponentImmediate<ProjectM.GenericCombatMovementData>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Modify_Combat_Movement_Buff/Server
	System.Void .ctor()

		base..ctor()
		return


