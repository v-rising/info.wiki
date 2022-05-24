Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickAfterDelay/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickAfterDelay/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Buff>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetComponent<ProjectM.Age>()

		    if (boolean2 != False)

		        ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickAfterDelay_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickAfterDelay_DataServer>()
		        System.Int32 eventId = component.GameplayEventId.EventId

		        ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		        game.CreateGameplayEvent()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickAfterDelay/Server
	System.Void .ctor()

		base..ctor()
		return


