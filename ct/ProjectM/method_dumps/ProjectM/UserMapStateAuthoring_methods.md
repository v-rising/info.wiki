Type: UserMapStateAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UserMapStateAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.CurrentMapZone>(entity, local4) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement> dynamicBuffer = .AddBuffer<ProjectM.UserMapZoneElement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserMapStateAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.UserMapZoneElement>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UserMapStateAuthoring
	System.Void .ctor()

		base..ctor()
		return


