Type: MagicaReductionMesh.DebugData:
	Base Class: 
		MagicaReductionMesh.ReductionMeshAccess

	Interfaces:

	Method: DispMeshInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0F4B0
		Ram Offset 0x183b106b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: System.String
			Default Value: 
	Method: DebugDrawShared:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0E5A0
		Ram Offset 0x183b0f7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: final
			Type: MagicaReductionMesh.FinalData
			Default Value: 
		Parameter 1:
			Name: drawTriangle
			Type: System.Boolean
			Default Value: True
		Parameter 2:
			Name: drawLine
			Type: System.Boolean
			Default Value: True
		Parameter 3:
			Name: drawTetra
			Type: System.Boolean
			Default Value: True
		Parameter 4:
			Name: drawVertexNormal
			Type: System.Boolean
			Default Value: True
		Parameter 5:
			Name: drawVertexTangent
			Type: System.Boolean
			Default Value: True
		Parameter 6:
			Name: drawNumber
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: maxPolygonCount
			Type: System.Int32
			Default Value: 2147483647
		Parameter 8:
			Name: layer
			Type: System.Int32
			Default Value: -1
		Parameter 9:
			Name: tetraIndex
			Type: System.Int32
			Default Value: -1
		Parameter 10:
			Name: tetraSize
			Type: System.Single
			Default Value: 1
		Parameter 11:
			Name: drawNumberList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 12:
			Name: axisSize
			Type: System.Single
			Default Value: 0.01
	Method: DrawTetra:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B0FB10
		Ram Offset 0x183b10d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: final
			Type: MagicaReductionMesh.FinalData
			Default Value: 
		Parameter 1:
			Name: tetraIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: tetraSize
			Type: System.Single
			Default Value: 
	Method: DebugDrawChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0E020
		Ram Offset 0x183b0f220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: final
			Type: MagicaReductionMesh.FinalData
			Default Value: 
		Parameter 1:
			Name: drawPosition
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: drawNormal
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: drawTriangle
			Type: System.Boolean
			Default Value: False
		Parameter 4:
			Name: drawNumber
			Type: System.Boolean
			Default Value: False
		Parameter 5:
			Name: maxVertexCount
			Type: System.Int32
			Default Value: 2147483647
		Parameter 6:
			Name: positionSize
			Type: System.Single
			Default Value: 0.001
		Parameter 7:
			Name: axisSize
			Type: System.Single
			Default Value: 0.01
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
