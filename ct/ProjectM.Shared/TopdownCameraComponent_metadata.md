Type: ProjectM.TopdownCameraComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: LerpEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PositionLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ZoomLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StandardMinZoom
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: StandardMaxZoom
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: StandardMaxPitch
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: StandardMinPitch
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: StandardZoomDistance
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: StartPitchPercent
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BuildZoomEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: BuildModeMinZoom
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BuildModeMaxZoom
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: BuildModeMaxPitch
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: BuildModeMinPitch
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: BuildModeZoomDistance
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: EnableMousePanning
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: LerpMousePan
		Type: System.Boolean
		Offset in Defining Type: 0x55
		Has Default: False

	Field: MousePanLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RotateBehaviour
		Type: ProjectM.MousePanRotateBehaviour
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: MouseAffectionCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x60
		Has Default: False

	Field: MaxMouseOffsetDistance
		Type: System.Single
		Offset in Defining Type: 0x45C
		Has Default: False

	Field: HorizontalFloatiness
		Type: System.Single
		Offset in Defining Type: 0x460
		Has Default: False

	Field: LookAtHeight
		Type: System.Single
		Offset in Defining Type: 0x464
		Has Default: False

	Field: RotationSpeedYaw
		Type: System.Single
		Offset in Defining Type: 0x468
		Has Default: False

	Field: RotationSpeedPitch
		Type: System.Single
		Offset in Defining Type: 0x46C
		Has Default: False

	Field: ControllerRotationSpeedYaw
		Type: System.Single
		Offset in Defining Type: 0x470
		Has Default: False

	Field: ControllerRotationSpeedPitch
		Type: System.Single
		Offset in Defining Type: 0x474
		Has Default: False

	Field: ZoomSpeed
		Type: System.Single
		Offset in Defining Type: 0x478
		Has Default: False

	Field: PitchStartZoomFraction
		Type: System.Single
		Offset in Defining Type: 0x47C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D8630
		Ram Offset 0x1827d9830
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: UpdateInstance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027D8A30
		Ram Offset 0x1827d9c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: ProjectM.TopdownCamera
			Default Value: 
	Method: UpdateInstanceState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027D8A20
		Ram Offset 0x1827d9c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: ProjectM.TopdownCameraState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D8C40
		Ram Offset 0x1827d9e40
		Virtual Method Slot: 65535
