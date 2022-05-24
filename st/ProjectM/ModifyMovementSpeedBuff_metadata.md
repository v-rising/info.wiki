Type: ProjectM.ModifyMovementSpeedBuff:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MoveSpeed
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MultiplyAdd
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x8
		Has Default: False
