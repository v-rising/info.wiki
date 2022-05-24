Type: ProjectM.Shared.Mathematics.Ray:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Shared.Mathematics.Ray>

	Field: Direction
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BD23A0
		Ram Offset 0x182bd35a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD1EF0
		Ram Offset 0x182bd30f0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD1FE0
		Ram Offset 0x182bd31e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02BD2060
		Ram Offset 0x182bd3260
		Virtual Method Slot: 2

	Method: Intersects:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD21F0
		Ram Offset 0x182bd33f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: plane
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
		Parameter 1:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: GetPoint:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x02BD2180
		Ram Offset 0x182bd3380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD23C0
		Ram Offset 0x182bd35c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BD1FE0
		Ram Offset 0x182bd31e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02BD2340
		Ram Offset 0x182bd3540
		Virtual Method Slot: 3
