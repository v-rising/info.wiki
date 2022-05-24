Type: SpellMovementAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		local4 = local5
		local4 = local6

		System.Boolean boolean = .AddComponentData<ProjectM.SpellMovement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Exclude<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Exclude<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.SpellMovement>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpellMovementAuthoring
	System.Void .ctor()
		this.CurveXLoops = 1

		base..ctor()
		return


