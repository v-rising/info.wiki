Type: ProjectM.Movement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Speed
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbilityCastSpeedMultipier
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: CanMove
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MoveInput
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ForcePositionData
		Type: ProjectM.ForcePositionData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LastNonZeroMoveInput
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x60
		Has Default: False

	Field: MoveStopAbilityData
		Type: ProjectM.MoveStopAbilityData
		Offset in Defining Type: 0x68
		Has Default: False

	Field: HasMoveStopData
		Type: System.Boolean
		Offset in Defining Type: 0x74
		Has Default: False
