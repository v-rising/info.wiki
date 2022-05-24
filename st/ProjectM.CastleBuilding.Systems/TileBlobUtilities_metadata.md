Type: ProjectM.Roofs.TileBlobUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: DrawWireframe:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BEA380
		Ram Offset 0x184beaf80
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
		File Offset 0x04BEA1E0
		Ram Offset 0x184beade0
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
		File Offset 0x04BEAEC0
		Ram Offset 0x184bebac0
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
		File Offset 0x04BEAF70
		Ram Offset 0x184bebb70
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
		File Offset 0x04BEA0D0
		Ram Offset 0x184beacd0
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
		File Offset 0x04BEAE40
		Ram Offset 0x184beba40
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
		File Offset 0x04BEADE0
		Ram Offset 0x184beb9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileX
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: tileZ
			Type: System.Int32
			Default Value: 