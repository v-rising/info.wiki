Type: GallopBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.GallopBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.GallopBuff>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GallopBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GallopBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


