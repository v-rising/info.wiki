Type: DeathBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DeathBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.DeathBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathBuffComponent
	System.Void .ctor()

		base..ctor()
		return


