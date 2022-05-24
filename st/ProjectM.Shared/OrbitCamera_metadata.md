Type: ProjectM.OrbitCamera:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Nested Types:
		ProjectM.OrbitCamera/LerpLambdaVars

	Field: LerpEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MinPitch
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: MaxPitch
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MinZoom
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MaxZoom
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ZoomSpeed
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: OverTheShoulderSensitivity
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AnchorHeightSensitivity
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: AutoRotationSensitivity
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MouseRotationSensitivity
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: BonusCustomTargetEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LerpLambdas
		Type: ProjectM.OrbitCamera/LerpLambdaVars
		Offset in Defining Type: 0x30
		Has Default: False
