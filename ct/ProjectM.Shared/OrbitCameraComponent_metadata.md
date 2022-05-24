Type: ProjectM.OrbitCameraComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DefaultYaw
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DefaultPitch
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LerpEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ZoomLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OrbitRotationLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AnchorRotationLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MouseRotationSensitivity
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: OverTheShoulderSensitivity
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AutoRotationSensitivity
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: AnchorHeightSensitivity
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MinZoom
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: MaxZoom
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MinPitch
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: MaxPitch
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ZoomSpeed
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: DefaultZoomDistance
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: AnchorHeightOffset
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386FA90
		Ram Offset 0x183870c90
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386FF20
		Ram Offset 0x183871120
		Virtual Method Slot: 65535
