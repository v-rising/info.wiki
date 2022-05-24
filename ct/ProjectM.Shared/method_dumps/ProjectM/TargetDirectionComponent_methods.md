Type: TargetDirectionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetDirectionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Single rotationSpeed = this.RotationSpeed

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create(entity, dstManager, True) //(Entity entity, EntityManager entityManager, Boolean value)
		ulong local14 = 0

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.Create(entity, dstManager, local14) //(Entity entity, EntityManager entityManager, Boolean value)
		ulong local19 = 0

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.Create(entity, dstManager, local19) //(Entity entity, EntityManager entityManager, Boolean value)

		Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> dynamicBuffer = entity.AddBuffer<ProjectM.Float3ModificationBuffer>()
		ulong local22 = 0

		ProjectM.ModifiableFloat3 modifiableFloat3 = ProjectM.ModifiableFloat3.Create()

		.Set()

		System.Boolean boolean = .AddComponentData<ProjectM.TargetDirection>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetDirectionComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TargetDirection>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetDirectionComponent
	System.Void .ctor()
		this.RotationSpeed = 360

		base..ctor()
		return


