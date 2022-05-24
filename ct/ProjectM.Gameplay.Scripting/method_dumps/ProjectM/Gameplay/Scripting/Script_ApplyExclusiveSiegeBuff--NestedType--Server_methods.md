Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyExclusiveSiegeBuff/Server
	static System.Void OnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)

		ProjectM.Gameplay.Scripting.Script_ApplyExclusiveSiegeBuff_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyExclusiveSiegeBuff_DataServer>()
		ProjectM.PrefabGUID local7 = component.NewBuffEntity

		game.SetComponentImmediate<ProjectM.SiegeWeapon>()

		if (component != 0)

		    if ( == 0)

		        game.SetComponentImmediate<ProjectM.SiegeWeapon>()

		        if (component != 0)

		            Unity.Transforms.Translation component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyExclusiveSiegeBuff_DataServer>()

		            if (component2 != 0)
		                System.Int32 local9 = local7.GuidHash

		                System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()

		                if (boolean != False)

		                    game.SetComponentImmediate<ProjectM.SiegeWeapon>()
		                    Unity.Entities.Entity target = gameplayEvent.Target

		                    game.DestroyImmediate(target) //(Entity entity)
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyExclusiveSiegeBuff/Server
	System.Void .ctor()

		base..ctor()
		return


