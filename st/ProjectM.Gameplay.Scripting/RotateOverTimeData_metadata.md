Type: ProjectM.Gameplay.Scripting.RotateOverTimeData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: RotationTarget
		Type: ProjectM.Gameplay.Scripting.RotationTarget
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RotationType
		Type: ProjectM.Gameplay.Scripting.RotationType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RotationAngle
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RotationCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0xC
		Has Default: False

	Field: UseCustomDuration
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CustomDuration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InitialRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x1C
		Has Default: False
