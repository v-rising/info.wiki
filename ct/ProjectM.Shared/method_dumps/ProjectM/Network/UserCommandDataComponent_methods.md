Type: UserCommandDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserCommandDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Network.InputCommandData>()
		System.Int32 100 = 100

		System.Boolean boolean2 = .AddComponentData<ProjectM.Network.InputCommandState>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserCommandDataComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Network.InputCommandData>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Network.InputCommandState>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserCommandDataComponent
	System.Void .ctor()

		base..ctor()
		return


