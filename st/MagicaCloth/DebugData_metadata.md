Type: MagicaReductionMesh.DebugData:
	Base Class: 
		MagicaReductionMesh.ReductionMeshAccess

	Interfaces:

	Method: DispMeshInfo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA2C40
		Ram Offset 0x181fa3840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: System.String
			Default Value: 
	Method: DebugDrawShared:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA1D30
		Ram Offset 0x181fa2930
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
		File Offset 0x01FA32A0
		Ram Offset 0x181fa3ea0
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
		File Offset 0x01FA17B0
		Ram Offset 0x181fa23b0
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
