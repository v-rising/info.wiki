Type: UseCombatAnimationStateComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UseCombatAnimationStateComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.UseCombatAnimationState>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseCombatAnimationStateComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseCombatAnimationStateComponent
	System.Void .ctor()

		base..ctor()
		return


