Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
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

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local2 != 0)

		    game.SetComponentImmediate<Unity.Transforms.Translation>(local2, local2) //(Entity entity, T component)

		    if (local2 != 0)

		        ProjectM.EntityOwner component = game.GetComponent<ProjectM.EntityOwner>()

		        ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner_DataServer>()

		        Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		          = component3.

		        game.SetComponentImmediate<Unity.Transforms.Translation>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Client
	System.Void .ctor()

		base..ctor()
		return


