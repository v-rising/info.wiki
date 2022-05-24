Type: ProjectM.Roofs.TileBlobUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: DrawWireframe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02CA6520
		Ram Offset 0x182ca7720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldOffset
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: rootType
			Type: ProjectM.Roofs.TileBlobRootType
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 3:
			Name: drawAsGizmo
			Type: System.Boolean
			Default Value: 
	Method: DrawLine:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CA6380
		Ram Offset 0x182ca7580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: pos2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: drawAsGizmo
			Type: System.Boolean
			Default Value: 
	Method: GetCornerCoord:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x02CA7060
		Ram Offset 0x182ca8260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldOffset
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: tileCoord
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: isSet
			Type: System.Boolean
			Default Value: 
	Method: GetEdgeCoord:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x02CA7110
		Ram Offset 0x182ca8310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldOffset
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: tileCoord
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: cornerA
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: edge
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: cornerB
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: fullEdge
			Type: System.Boolean
			Default Value: 
	Method: DrawBox:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02CA6270
		Ram Offset 0x182ca7470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cornerCoord
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: worldCoord
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetCoord:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x02CA6FE0
		Ram Offset 0x182ca81e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileX
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: tileZ
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: yHeightFactor
			Type: System.Single
			Default Value: 
	Method: GetCoord:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x02CA6F80
		Ram Offset 0x182ca8180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileX
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: tileZ
			Type: System.Int32
			Default Value: 