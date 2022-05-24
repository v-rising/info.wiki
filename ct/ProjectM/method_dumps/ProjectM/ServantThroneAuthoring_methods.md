Type: ServantThroneAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantThroneAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> dynamicBuffer = .AddBuffer<ProjectM.ActiveServantMission>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantThroneAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ActiveServantMission>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantThroneAuthoring
	System.Void .ctor()

		base..ctor()
		return


