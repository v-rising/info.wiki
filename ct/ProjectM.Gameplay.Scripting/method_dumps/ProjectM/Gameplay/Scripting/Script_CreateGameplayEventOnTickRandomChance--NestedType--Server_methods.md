Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer>()

		if (local2 != 0)

		    ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer>()
		    ulong local5 = 0

		    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		    if (constant16 < random)
		    else

		        ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		        game.CreateGameplayEvent()
		    endif
            

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server
	System.Void .ctor()

		base..ctor()
		return


