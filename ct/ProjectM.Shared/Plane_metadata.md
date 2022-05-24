Type: ProjectM.Shared.Mathematics.Plane:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Shared.Mathematics.Plane>

	Field: Distance
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Normal
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038783B0
		Ram Offset 0x1838795b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038786C0
		Ram Offset 0x1838798c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: normal
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: d
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038784C0
		Ram Offset 0x1838796c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03878440
		Ram Offset 0x183879640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: b
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: c
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: d
			Type: System.Single
			Default Value: 
	Method: Dot:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03877A40
		Ram Offset 0x183878c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: Dot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03877A80
		Ram Offset 0x183878c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.Single
			Default Value: 
	Method: DotCoordinate:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03877950
		Ram Offset 0x183878b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DotCoordinate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038779A0
		Ram Offset 0x183878ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.Single
			Default Value: 
	Method: DotNormal:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x038779D0
		Ram Offset 0x183878bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DotNormal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03877A10
		Ram Offset 0x183878c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.Single
			Default Value: 
	Method: Normalize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03877D80
		Ram Offset 0x183878f80
		Virtual Method Slot: 65535

	Method: Normalize:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Plane
		File Offset 0x03877EB0
		Ram Offset 0x1838790b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: Normalize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03878000
		Ram Offset 0x183879200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x038787C0
		Ram Offset 0x1838799c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: plane1
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
		Parameter 1:
			Name: plane2
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03878760
		Ram Offset 0x183879960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: plane1
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
		Parameter 1:
			Name: plane2
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03877AC0
		Ram Offset 0x183878cc0
		Virtual Method Slot: 0

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03877B80
		Ram Offset 0x183878d80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03877CD0
		Ram Offset 0x183878ed0
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03878300
		Ram Offset 0x183879500
		Virtual Method Slot: 3

	Method: FromNormalAndPosition:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Plane
		File Offset 0x03877BE0
		Ram Offset 0x183878de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: normal
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: pointOnPlane
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Raycast:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03878150
		Ram Offset 0x183879350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ray
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
		Parameter 1:
			Name: enter
			Type: System.Single
			Default Value: 