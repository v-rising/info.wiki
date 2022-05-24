Type: UnitLevelComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLevelComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.UnitLevel>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLevelComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.UnitLevel>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLevelComponent
	System.Void .ctor()

		base..ctor()
		return


