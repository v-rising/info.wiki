Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer,ProjectM.Buff> local2 = .GetComponents<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer, ProjectM.Buff>()
		  = local2.



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff/Server
	static System.Void OnDamageTaken(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ProjectM.StatType statType = statChangeEvent.StatType
		ulong local4 = 0

		if (statType == 0)

		    if (local4 > statChangeEvent.Change)

		        ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer>()
		        ProjectM.StatType statType2 = statChangeEvent.StatType

		        if (statType2 == 0)

		            if (local4 > statChangeEvent.Change)

		                ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff/Server
	static System.Void OnTargetDeath(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer,ProjectM.Buff> components = .GetComponents<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff_DataServer, ProjectM.Buff>()
		  = components.
		ulong local4 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local4 != 0)

		    Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		    game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local2) //(Entity entity, T component)

		    if (entity != 0)

		        game.SetComponentImmediate<Unity.Transforms.Translation>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Debuff/Server
	System.Void .ctor()

		base..ctor()
		return


