Type: ProjectM.TopdownCameraState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Nested Types:
		ProjectM.TopdownCameraState/LerpVariables

	Field: LastTargetEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Yaw
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PitchPercent
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: LastTarget
		Type: ProjectM.TopdownCameraState/LerpVariables
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Target
		Type: ProjectM.TopdownCameraState/LerpVariables
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Current
		Type: ProjectM.TopdownCameraState/LerpVariables
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LastLookAtMouseOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FrozenMousePanPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: RotatedLookAtOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x88
		Has Default: False

	Field: InBuildMode
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Field: EnableMousePanning
		Type: System.Boolean
		Offset in Defining Type: 0x95
		Has Default: False

	Field: ZoomSettings
		Type: ProjectM.ZoomSettings
		Offset in Defining Type: 0x98
		Has Default: False

	Field: InstantJump
		Type: System.Boolean
		Offset in Defining Type: 0xA8
		Has Default: False
