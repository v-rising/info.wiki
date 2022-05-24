Type: FreeCameraComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Int32 1 = 1
		ProjectM.WorldType[] local5 = new ProjectM.WorldType[0]
		local5[0] = 4

		ProjectM.ConversionUtilities.StripEntityFromWorldsExcept(dstManager, entity, local5) //(EntityManager dstManager, Entity entity, WorldType[] worlds)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Component component)

		System.Boolean boolean = conversionSystem.AddComponent<Unity.Transforms.Translation>(entity) //(Entity entity)

		System.Boolean boolean2 = conversionSystem.AddComponent<ProjectM.CustomCameraTarget>(entity) //(Entity entity)
		System.Single mouseRotationSensitivity = this.MouseRotationSensitivity
		System.Boolean lerpEnabled = this.LerpEnabled

		System.Boolean boolean3 = conversionSystem.AddComponentData<ProjectM.FreeCamera>()
		  = .
		local16 = local18

		System.Boolean boolean4 = .AddComponentData<ProjectM.FreeCameraState>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraComponent
	System.Void .ctor()
		this.BaseMovementSpeed = 8
		this.LerpEnabled = True
		this.MouseRotationSensitivity = 1
		this.SpeedChangeSensitivity = 3
		this.SpeedCrawlMultiplier = 1
		this.SpeedBoostMultiplier = 1
		this.PositionLerpStrength = 5
		this.RotationLerpStrength = 8

		base..ctor()
		return


