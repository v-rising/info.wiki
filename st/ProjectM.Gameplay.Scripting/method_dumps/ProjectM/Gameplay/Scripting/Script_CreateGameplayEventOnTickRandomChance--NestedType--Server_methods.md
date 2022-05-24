Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer>()

		if (local2 == 0)
            goto INSN_1819033E6
        endif

		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer>()
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		if (constant16 >= random)
            goto INSN_181903394
        endif

		INSN_181903394:

		ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		game.CreateGameplayEvent()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance_DataServer>()

		INSN_1819033E6:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickRandomChance/Server
	System.Void .ctor()

		base..ctor()
		return


