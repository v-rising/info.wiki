Type: ProjectM.Terrain.PolygonUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsInPolygon:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BC5090
		Ram Offset 0x182bc6290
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
		File Offset 0x02BC4BE0
		Ram Offset 0x182bc5de0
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
		File Offset 0x02BC4F30
		Ram Offset 0x182bc6130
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
		File Offset 0x02BC4E60
		Ram Offset 0x182bc6060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: polygon
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
			Default Value: 
	Method: CrossProductLength:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02BC4B90
		Ram Offset 0x182bc5d90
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