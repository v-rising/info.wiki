Type: ProjectM.OrbitCameraState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.OrbitCameraState/LerpVariables

	Field: AnchorHeightOffset
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AutomaticRotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UseCustomLookAtTarget
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CustomLookAtTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FollowTargetObjectRotation
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: LastTargetEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OverTheShoulderOffset
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LastTarget
		Type: ProjectM.OrbitCameraState/LerpVariables
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Target
		Type: ProjectM.OrbitCameraState/LerpVariables
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Current
		Type: ProjectM.OrbitCameraState/LerpVariables
		Offset in Defining Type: 0x74
		Has Default: False
