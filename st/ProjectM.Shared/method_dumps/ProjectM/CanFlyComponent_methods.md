Type: CanFlyComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CanFlyComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create(entity, dstManager, local6) //(Entity entity, EntityManager entityManager, Boolean value)

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()

		System.Boolean boolean = entity.AddComponentData<ProjectM.CanFly>(entity, local6) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CanFlyComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.CanFly>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CanFlyComponent
	System.Void .ctor()
		this.FlyingHeight = 6
		this.VerticalSpeed = 15
		this.VerticalAcceleration = 5
		this.HeightAboveObstacle = 5

		base..ctor()
		return


