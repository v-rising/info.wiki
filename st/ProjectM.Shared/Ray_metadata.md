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
		File Offset 0x01208A60
		Ram Offset 0x181209660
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
		File Offset 0x012085B0
		Ram Offset 0x1812091b0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012086A0
		Ram Offset 0x1812092a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01208720
		Ram Offset 0x181209320
		Virtual Method Slot: 2

	Method: Intersects:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012088B0
		Ram Offset 0x1812094b0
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
		File Offset 0x01208840
		Ram Offset 0x181209440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: distance
			Type: System.Single
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01208A80
		Ram Offset 0x181209680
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
		File Offset 0x012086A0
		Ram Offset 0x1812092a0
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
		File Offset 0x01208A00
		Ram Offset 0x181209600
		Virtual Method Slot: 3
