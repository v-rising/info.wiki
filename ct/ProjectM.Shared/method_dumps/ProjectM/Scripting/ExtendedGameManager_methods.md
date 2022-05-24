Type: ExtendedGameManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ExtendedGameManager
	static System.Void SetBehaviourTreeState(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.Behaviours.GenericEnemyState state)
		System.Int32 local3 = state.value__

		Unity.Entities.Entity entity = .CreateEntity()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return


