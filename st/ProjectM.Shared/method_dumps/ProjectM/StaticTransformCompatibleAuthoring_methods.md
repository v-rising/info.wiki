Type: StaticTransformCompatibleAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformCompatibleAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = .AddComponent<ProjectM.StaticTransformCompatible>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformCompatibleAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.StaticTransformCompatible>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StaticTransformCompatibleAuthoring
	System.Void .ctor()

		base..ctor()
		return


