Type: MoveTowardsRotationBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveTowardsRotationBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.MoveTowardsRotationBuff>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveTowardsRotationBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveTowardsRotationBuffComponent
	System.Void .ctor()

		base..ctor()
		return


