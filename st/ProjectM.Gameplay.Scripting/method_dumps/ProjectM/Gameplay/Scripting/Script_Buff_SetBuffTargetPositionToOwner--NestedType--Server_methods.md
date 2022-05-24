Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetBuffTargetPositionToOwner/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local2 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (local2 != 0)

		        ProjectM.EntityOwner component = game.GetComponent<ProjectM.EntityOwner>()

		        ProjectM.Gameplay.Scripting.Script_Buff_SetBuffTargetPositionToOwner_DataServer component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_SetBuffTargetPositionToOwner_DataServer>()
		          = component2.

		        Unity.Transforms.Translation component3 = game.GetComponent<Unity.Transforms.Translation>()
		          = component3.

		        Unity.Transforms.Rotation component4 = game.GetComponent<Unity.Transforms.Rotation>()

		        [instruction error - managed method being called is null]
		          = component4.

		        game.SetComponentImmediate<Unity.Transforms.Translation>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetBuffTargetPositionToOwner/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		System.Int32 88 = 88

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.Blood>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_SetBuffTargetPositionToOwner/Server
	System.Void .ctor()

		base..ctor()
		return


