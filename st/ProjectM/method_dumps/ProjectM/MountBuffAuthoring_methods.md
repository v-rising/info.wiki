Type: MountBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponent<ProjectM.MountBuff>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.Velocity>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<ProjectM.TargetDirection>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.MountBuff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


