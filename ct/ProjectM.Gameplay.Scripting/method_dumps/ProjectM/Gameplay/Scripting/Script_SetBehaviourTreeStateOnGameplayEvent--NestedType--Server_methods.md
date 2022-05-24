Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetBehaviourTreeStateOnGameplayEvent/Server
	static System.Void OnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& evt)

		ProjectM.Gameplay.Scripting.Script_SetBehaviourTreeStateOnGameplayEvent_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_SetBehaviourTreeStateOnGameplayEvent_DataServer>()
		ProjectM.Behaviours.GenericEnemyState local5 = component.State

		ProjectM.Scripting.ExtendedGameManager.SetBehaviourTreeState(game, self, local5) //(ServerGameManager& game, SelfServer& self, GenericEnemyState state)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SetBehaviourTreeStateOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


