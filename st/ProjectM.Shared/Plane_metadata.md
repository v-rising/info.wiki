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
		File Offset 0x01D3D3A0
		Ram Offset 0x181d3dfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3D6B0
		Ram Offset 0x181d3e2b0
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
		File Offset 0x01D3D4B0
		Ram Offset 0x181d3e0b0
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
		File Offset 0x01D3D430
		Ram Offset 0x181d3e030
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
		File Offset 0x01D3CA30
		Ram Offset 0x181d3d630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float4
			Default Value: 
	Method: Dot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3CA70
		Ram Offset 0x181d3d670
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
		File Offset 0x01D3C940
		Ram Offset 0x181d3d540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DotCoordinate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3C990
		Ram Offset 0x181d3d590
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
		File Offset 0x01D3C9C0
		Ram Offset 0x181d3d5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DotNormal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3CA00
		Ram Offset 0x181d3d600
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
		File Offset 0x01D3CD70
		Ram Offset 0x181d3d970
		Virtual Method Slot: 65535

	Method: Normalize:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Plane
		File Offset 0x01D3CEA0
		Ram Offset 0x181d3daa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: Normalize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D3CFF0
		Ram Offset 0x181d3dbf0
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
		File Offset 0x01D3D7B0
		Ram Offset 0x181d3e3b0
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
		File Offset 0x01D3D750
		Ram Offset 0x181d3e350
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
		File Offset 0x01D3CAB0
		Ram Offset 0x181d3d6b0
		Virtual Method Slot: 0

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D3CB70
		Ram Offset 0x181d3d770
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Shared.Mathematics.Plane
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01D3CCC0
		Ram Offset 0x181d3d8c0
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D3D2F0
		Ram Offset 0x181d3def0
		Virtual Method Slot: 3

	Method: FromNormalAndPosition:
		Accessibility: Public
		Return Type: ProjectM.Shared.Mathematics.Plane
		File Offset 0x01D3CBD0
		Ram Offset 0x181d3d7d0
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
		File Offset 0x01D3D140
		Ram Offset 0x181d3dd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ray
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
		Parameter 1:
			Name: enter
			Type: System.Single
			Default Value: 