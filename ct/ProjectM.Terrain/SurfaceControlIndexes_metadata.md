Type: ProjectM.Terrain.SurfaceControlIndexes:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: SurfaceIndex1
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SurfaceIndex2
		Type: System.Byte
		Offset in Defining Type: 0x1
		Has Default: False

	Field: SurfaceIndex3
		Type: System.Byte
		Offset in Defining Type: 0x2
		Has Default: False

	Field: SurfaceIndex4
		Type: System.Byte
		Offset in Defining Type: 0x3
		Has Default: False

	Method: op_Implicit:
		Accessibility: Public
		Return Type: UnityEngine.Color32
		File Offset 0x02A25BA0
		Ram Offset 0x182a26da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.Terrain.SurfaceControlIndexes
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlIndexes
		File Offset 0x02A25B70
		Ram Offset 0x182a26d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: UnityEngine.Color32
			Default Value: 
	Method: GetSurfaceIndex:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceIndex
		File Offset 0x02A25A10
		Ram Offset 0x182a26c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
	Method: SetSurfaceIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A25AD0
		Ram Offset 0x182a26cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: surfaceIndex
			Type: ProjectM.Terrain.SurfaceIndex
			Default Value: 
	Method: FindChannelForIndex:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Byte>
		File Offset 0x02A25900
		Ram Offset 0x182a26b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfaceIndex
			Type: System.Nullable`1<ProjectM.Terrain.SurfaceIndex>
			Default Value: 
	Method: FromInt:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlIndexes
		File Offset 0x02A259D0
		Ram Offset 0x182a26bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packedData
			Type: System.Int32
			Default Value: 
	Method: IsAdditive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02A25AB0
		Ram Offset 0x182a26cb0
		Virtual Method Slot: 65535
