Type: ProjectM.Follower:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Followed
		Type: ProjectM.ModifiableEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Offset
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x14
		Has Default: False

	Field: LastOffsetUpdateTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ModeModifiable
		Type: ProjectM.ModifiableInt
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Stationary
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x34
		Has Default: False

	Field: InheritRotationWhenStationary
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_Mode:
		Accessibility: Public
		Return Type: ProjectM.FollowMode
		File Offset 0x00C76B20
		Ram Offset 0x180c77d20
		Virtual Method Slot: 65535
