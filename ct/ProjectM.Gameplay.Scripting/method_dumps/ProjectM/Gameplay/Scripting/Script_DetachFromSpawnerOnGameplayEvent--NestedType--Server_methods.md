Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DetachFromSpawnerOnGameplayEvent/Server
	static System.Void OnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		Unity.Entities.Entity entity = .CreateEntity()

		game.AddComponentData<ProjectM.DetachEntityFromSpawnerEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DetachFromSpawnerOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


