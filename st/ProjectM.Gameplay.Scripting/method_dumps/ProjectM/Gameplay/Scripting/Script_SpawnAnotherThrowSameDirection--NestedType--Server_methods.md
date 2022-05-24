Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnAnotherThrowSameDirection/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local5 = random.state

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (random != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (random != 0)

		        Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		        game.SetComponentImmediate<Unity.Transforms.Translation>(entity, local2) //(Entity entity, T component)

		        if (entity != 0)

		            Unity.Mathematics.float2 float2 = local5.NextFloat2Direction()
		            ulong local10 = 0

		            game.SetComponentImmediate<ProjectM.TargetAoE>(entity, local2) //(Entity entity, T component)

		            game.SetComponentImmediate<Unity.Transforms.Translation>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnAnotherThrowSameDirection/Server
	System.Void .ctor()

		base..ctor()
		return


