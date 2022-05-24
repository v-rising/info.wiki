Type: OrbitCameraComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Int32 1 = 1
		ProjectM.WorldType[] local5 = new ProjectM.WorldType[0]
		local5[0] = 4

		ProjectM.ConversionUtilities.StripEntityFromWorldsExcept(dstManager, entity, local5) //(EntityManager dstManager, Entity entity, WorldType[] worlds)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Component component)

		System.Boolean boolean = conversionSystem.AddComponent<Unity.Transforms.Translation>(entity) //(Entity entity)

		System.Boolean boolean2 = conversionSystem.AddComponent<ProjectM.CustomCameraTarget>(entity) //(Entity entity)
		System.Boolean lerpEnabled = this.LerpEnabled
		System.Single minZoom = this.MinZoom
		System.Single maxZoom = this.MaxZoom
		maxZoom = local17
		local16 = local18
		maxZoom = local20
		local16 = local19
		maxZoom = local23
		minZoom = local13
		local16 = local22
		minZoom = local14
		local21 = local24

		System.Boolean boolean3 = conversionSystem.AddComponentData<ProjectM.OrbitCamera>()
		  = .

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		ulong local29 = 0

		[instruction error - managed method being called is null]
		ulong local31 = 0

		[instruction error - managed method being called is null]
		ulong local38 = 0

		[instruction error - managed method being called is null]
		minZoom = local30
		minZoom = local32
		minZoom = local33

		System.Boolean boolean4 = local38.AddComponentData<ProjectM.OrbitCameraState>(entity, local29) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraComponent
	System.Void .ctor()
		this.LerpEnabled = True
		this.PositionLerpStrength = 5
		this.ZoomLerpStrength = 6
		this.OrbitRotationLerpStrength = 6
		this.AnchorRotationLerpStrength = 6
		this.MouseRotationSensitivity = 1
		this.OverTheShoulderSensitivity = 1
		this.AutoRotationSensitivity = 1
		this.AnchorHeightSensitivity = 1
		this.MinZoom = 0.5
		this.MaxZoom = 150
		this.MinPitch = 45
		this.MaxPitch = 80
		this.ZoomSpeed = 0.5
		this.DefaultZoomDistance = 5
		this.AnchorHeightOffset = 1.5

		base..ctor()
		return


