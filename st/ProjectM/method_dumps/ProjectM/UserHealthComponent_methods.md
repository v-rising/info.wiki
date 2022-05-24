Type: UserHealthComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UserHealthComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .AddComponent<ProjectM.UserHealth>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserHealthComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.UserHealth>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UserHealthComponent
	System.Void .ctor()

		base..ctor()
		return


