Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()

		if (local2 != 0)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)

		        ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()

		        ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		        Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local2 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (local2 != 0)

		        ProjectM.EntityOwner component = game.GetComponent<ProjectM.EntityOwner>()

		        ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()

		        ProjectM.GrabBuff component3 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()

		        if (component3 != 0)

		            Unity.Transforms.Translation component4 = game.GetComponent<Unity.Transforms.Translation>()
		              = component4.

		            game.SetComponentImmediate<Unity.Transforms.Translation>()
		        else

		            game.DestroyImmediate()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		System.Int32 88 = 88

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.Blood>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Server
	System.Void .ctor()

		base..ctor()
		return


