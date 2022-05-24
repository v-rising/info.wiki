Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor/Server
	static Unity.Entities.Entity GetEntity(ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_Target target, ProjectM.Scripting.SelfServer& self, ProjectM.Scripting.ServerGameManager& game)
		System.Int32 local3 = target.value__

		if (local3 == 0)
		    return constant9
		endif
        

		if (local3 != 1)
            goto INSN_181900C23
        endif

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()
		return local5

		INSN_181900C23:

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_DataServer>()
		ProjectM.ModificationId modId = component.ModId

		Unity.Entities.Entity entity = ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor/Server.GetEntity(modId, self, game) //(Script_Buff_ModifyAggroFactor_Target target, SelfServer& self, ServerGameManager& game)

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_DataServer>()

		if (entity != 0)

		    System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		      = entity.

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_DataServer>()

		    game.SetComponentImmediate<ProjectM.Aggroable>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor_DataServer>()
		ProjectM.ModificationId modId = component.ModId

		Unity.Entities.Entity entity = ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor/Server.GetEntity()

		game.SetComponentImmediate<ProjectM.Aggroable>(entity, local2) //(Entity entity, T component)

		if (entity != 0)
		    System.Int32 local7 = modId.Id

		    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()

		    game.SetComponentImmediate<ProjectM.Aggroable>(entity, local2) //(Entity entity, T component)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ModifyAggroFactor/Server
	System.Void .ctor()

		base..ctor()
		return


