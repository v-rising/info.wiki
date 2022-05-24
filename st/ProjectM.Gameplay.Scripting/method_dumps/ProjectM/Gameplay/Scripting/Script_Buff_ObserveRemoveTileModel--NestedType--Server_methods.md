Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)
		    ulong local4 = 0

		    game.AddComponentData<ProjectM.Tiles.DisabledTileModel>(local2, local4) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)
		    Unity.Entities.EntityManager _EntityManager = game._EntityManager

		    System.Boolean boolean2 = .RemoveComponent<ProjectM.Tiles.DisabledTileModel>(local2) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_ObserveRemoveTileModel/Server
	System.Void .ctor()

		base..ctor()
		return


