Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlayTileModelBlueprintDestroySequenceComponent/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Tiles.TileModel component2 = game.GetComponent<ProjectM.Buff>()

		if (component2 != 0)

		    ProjectM.BlueprintData component3 = game.GetComponent<ProjectM.Buff>()

		    if (component3 != 0)

		        ProjectM.BlueprintData component4 = .GetComponent<ProjectM.BlueprintData>()
		        ProjectM.SequenceGUID dismantledSequence = component4.DismantledSequence
		        ulong local9 = 0

		        game.PlaySequenceOnTarget()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PlayTileModelBlueprintDestroySequenceComponent/Server
	System.Void .ctor()

		base..ctor()
		return


