Type: PlayerCharacterAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCharacterAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.PlayerCharacter>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCharacterAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.PlayerCharacter>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerCharacterAuthoring
	System.Void .ctor()

		base..ctor()
		return


