Type: ProjectM.AiMove_Shared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Waypoint
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: NextWaypoint
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x8
		Has Default: False

	Field: HasWaypoint
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: HasNextWaypoint
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Method: SetWaypoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAFB90
		Ram Offset 0x180fb0790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SetNextWaypoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAFB80
		Ram Offset 0x180fb0780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.int2
			Default Value: 