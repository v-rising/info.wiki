Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DisableTileLineOfSight/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Tiles.TileModel component2 = game.GetComponent<ProjectM.Buff>()

		if (component2 != 0)

		    ProjectM.Tiles.TileModel component3 = game.GetComponent<ProjectM.Tiles.TileModel>()

		    game.SetComponentImmediate<ProjectM.Tiles.TileModel>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DisableTileLineOfSight/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Tiles.TileModel component2 = game.GetComponent<ProjectM.Buff>()

		if (component2 != 0)

		    ProjectM.Tiles.TileModel component3 = game.GetComponent<ProjectM.Tiles.TileModel>()

		    game.SetComponentImmediate<ProjectM.Tiles.TileModel>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DisableTileLineOfSight/Server
	System.Void .ctor()

		base..ctor()
		return


