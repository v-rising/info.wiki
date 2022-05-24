Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ClusterBomb_Cast/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local6 = random.state

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (random != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (random != 0)

		        if (random > 0)
		            System.UInt32 local9 = random.state

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		            game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local2) //(Entity entity, T component)

		            if (entity != 0)

		                Unity.Mathematics.float2 float2 = local6.NextFloat2Direction()

		                game.SetComponentImmediate<ProjectM.TargetAoE>(entity, local2) //(Entity entity, T component)

		                game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local2) //(Entity entity, T component)
		            endif
                    
		            local3 += 1
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ClusterBomb_Cast/Server
	System.Void .ctor()

		base..ctor()
		return


