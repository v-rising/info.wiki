Type: TopdownCameraComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single maxMouseOffsetDistance = this.MaxMouseOffsetDistance
		System.Int64 local9 = 7
		entity. = maxMouseOffsetDistance
		entity. = 
		entity. = maxMouseOffsetDistance
		entity. = 
		entity. = maxMouseOffsetDistance
		entity. = 
		entity. = maxMouseOffsetDistance
		entity. = 
		entity.Index = maxMouseOffsetDistance
		System.Single standardZoomDistance = this.StandardZoomDistance
		entity. = 
		entity. = maxMouseOffsetDistance
		entity. = 
		entity. = maxMouseOffsetDistance
		entity. = 
		entity. = maxMouseOffsetDistance
		entity. = local9
		entity. = local9
		local13 = local15
		local13 = local19
		local12 = local23
		local13 = local11
		local12 = local21
		System.Single lookAtHeight = this.LookAtHeight
		local12 = local25
		System.Single startPitchPercent = this.StartPitchPercent
		System.Boolean enableMousePanning = this.EnableMousePanning
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.
		  = enableMousePanning.

		System.Boolean boolean = .AddComponentData<ProjectM.TopdownCamera>()
		entity.Index = constant9
		entity. = lookAtHeight
		entity. = constant9
		entity. = lookAtHeight
		entity. = constant9
		entity. = lookAtHeight
		entity. = constant9
		entity. = lookAtHeight
		entity. = constant9
		entity. = lookAtHeight
		entity. = boolean
		entity. = boolean

		System.Boolean boolean2 = .AddComponentData<ProjectM.TopdownCameraState>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraComponent
	System.Void UpdateInstance(ProjectM.TopdownCamera& component)
		System.Single rotationSpeedYaw = this.RotationSpeedYaw
		component.RotationSpeedYaw = rotationSpeedYaw
		System.Single rotationSpeedPitch = this.RotationSpeedPitch
		component.RotationSpeedPitch = rotationSpeedPitch
		System.Single controllerRotationSpeedYaw = this.ControllerRotationSpeedYaw
		component.ControllerRotationSpeedYaw = controllerRotationSpeedYaw
		System.Single controllerRotationSpeedPitch = this.ControllerRotationSpeedPitch
		component.ControllerRotationSpeedPitch = controllerRotationSpeedPitch
		System.Single zoomSpeed = this.ZoomSpeed
		component.ZoomSpeed = zoomSpeed
		ProjectM.MousePanRotateBehaviour rotateBehaviour = this.RotateBehaviour
		component.RotateBehaviour = rotateBehaviour
		System.Single maxMouseOffsetDistance = this.MaxMouseOffsetDistance
		component.MaxMouseOffsetDistance = maxMouseOffsetDistance
		System.Int64 local9 = 7
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = 
		component.MouseAffectionCurve = local9
		component.MouseAffectionCurve = local9
		System.Single horizontalFloatiness = this.HorizontalFloatiness
		component.HorizontalFloatiness = horizontalFloatiness
		System.Single standardMinZoom = this.StandardMinZoom
		standardMinZoom = local12
		standardMinZoom = local11
		standardMinZoom = local13
		component.StandardZoomSettings = standardMinZoom
		System.Single standardZoomDistance = this.StandardZoomDistance
		component.StandardZoomDistance = standardZoomDistance
		System.Boolean buildZoomEnabled = this.BuildZoomEnabled
		component.BuildZoomEnabled = buildZoomEnabled
		System.Single buildModeMinZoom = this.BuildModeMinZoom
		buildModeMinZoom = local19
		buildModeMinZoom = local18
		buildModeMinZoom = local20
		component.BuildModeZoomSettings = buildModeMinZoom
		System.Single buildModeZoomDistance = this.BuildModeZoomDistance
		component.BuildModeZoomDistance = buildModeZoomDistance
		System.Boolean lerpEnabled = this.LerpEnabled
		component.LerpEnabled = lerpEnabled
		System.Boolean lerpMousePan = this.LerpMousePan
		component.LerpMousePan = lerpMousePan
		System.Single positionLerpStrength = this.PositionLerpStrength
		component.LerpLambdas = positionLerpStrength
		System.Single mousePanLerpStrength = this.MousePanLerpStrength
		component.LerpLambdas.MousePanLambda = mousePanLerpStrength
		System.Single zoomLerpStrength = this.ZoomLerpStrength
		component.LerpLambdas.ZoomLambda = zoomLerpStrength
		System.Single zoomLerpStrength2 = this.ZoomLerpStrength
		component.LerpLambdas.PitchLambda = zoomLerpStrength2
		System.Single pitchStartZoomFraction = this.PitchStartZoomFraction
		component.PitchStartZoomFraction = pitchStartZoomFraction
		System.Single lookAtHeight = this.LookAtHeight
		component.LookAtHeight = lookAtHeight
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraComponent
	System.Void UpdateInstanceState(ProjectM.TopdownCameraState& component)
		System.Boolean enableMousePanning = this.EnableMousePanning
		component.EnableMousePanning = enableMousePanning
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraComponent
	System.Void .ctor()
		this.LerpEnabled = True
		this.PositionLerpStrength = 5
		this.ZoomLerpStrength = 6
		this.StandardMinZoom = 5
		this.StandardMaxZoom = 20
		this.StandardMaxPitch = 75
		this.StandardMinPitch = 45
		this.StandardZoomDistance = 10
		this.StartPitchPercent = 1
		this.BuildModeMinZoom = 5
		this.BuildModeMaxZoom = 20
		this.BuildModeMaxPitch = 75
		this.BuildModeMinPitch = 45
		this.BuildModeZoomDistance = 10
		this.LerpMousePan = True
		this.MousePanLerpStrength = 5
		this.MaxMouseOffsetDistance = 25
		this.HorizontalFloatiness = 0.43
		this.LookAtHeight = 0.5
		this.RotationSpeedYaw = 0.005
		this.RotationSpeedPitch = 0.005
		this.ControllerRotationSpeedYaw = 0.025
		this.ControllerRotationSpeedPitch = 0.025
		this.ZoomSpeed = 1
		this.PitchStartZoomFraction = 0.5

		base..ctor()
		return


