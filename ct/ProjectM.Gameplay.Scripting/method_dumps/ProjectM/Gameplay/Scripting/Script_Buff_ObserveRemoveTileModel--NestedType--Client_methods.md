Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)
		    ulong local4 = 0

		    game.AddComponentData<ProjectM.Tiles.DisabledTileModel>(local2, local4) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    System.Boolean boolean2 = game.HasComponent<ProjectM.Tiles.DisabledTileModel>(local2) //(Entity entity)

		    if (boolean2 == False)
		        ulong local5 = 0

		        game.AddComponentData<ProjectM.Tiles.DisabledTileModel>(local2, local5) //(Entity entity, T componentData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Client
	static System.Void Destroy(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = game._EntityManager

		    System.Boolean boolean2 = .RemoveComponent<ProjectM.Tiles.DisabledTileModel>(local2) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Client
	System.Void .ctor()

		base..ctor()
		return


