Type: AllyPermissionsComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AllyPermissionsComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.AllyPermission> dynamicBuffer = .AddBuffer<ProjectM.AllyPermission>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AllyPermissionsComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AllyPermission>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AllyPermissionsComponent
	System.Void .ctor()

		base..ctor()
		return


