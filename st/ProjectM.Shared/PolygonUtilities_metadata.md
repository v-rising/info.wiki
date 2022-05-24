Type: ProjectM.Terrain.PolygonUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsInPolygon:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FB740
		Ram Offset 0x1811fc340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: polygon
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
			Default Value: 
	Method: DistanceToPolygon:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011FB290
		Ram Offset 0x1811fbe90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: polygon
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
			Default Value: 
	Method: IsInPolygon:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FB5E0
		Ram Offset 0x1811fc1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: point
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: polygon
			Type: UnityEngine.Vector3[]
			Default Value: 
	Method: IsConvexPolygon:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FB510
		Ram Offset 0x1811fc110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: polygon
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
			Default Value: 
	Method: CrossProductLength:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x011FB240
		Ram Offset 0x1811fbe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: c
			Type: Unity.Mathematics.float2
			Default Value: 