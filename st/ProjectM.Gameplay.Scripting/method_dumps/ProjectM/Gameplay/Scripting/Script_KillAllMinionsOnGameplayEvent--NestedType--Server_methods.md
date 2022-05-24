Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_KillAllMinionsOnGameplayEvent/Server
	static System.Void OnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.MinionBuffer component2 = game.GetComponent<ProjectM.Buff>()

		if (component2 != 0)
		    ulong local7 = 0
		    Unity.Entities.EntityManager _EntityManager = game._EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    game.AddComponentData<ProjectM.KillAllMinionsEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_KillAllMinionsOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


