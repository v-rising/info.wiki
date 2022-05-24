Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateEventOnResourceNodeDestroy/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Dead>()

		if (boolean != False)

		    Unity.Entities.Entity entity = game.CreateEvent<ProjectM.Gameplay.Scripting.ResourceNodeDestroyEvent>(local2) //(T value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateEventOnResourceNodeDestroy/Server
	System.Void .ctor()

		base..ctor()
		return


