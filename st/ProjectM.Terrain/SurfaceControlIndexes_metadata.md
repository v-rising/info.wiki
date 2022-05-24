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
		File Offset 0x01114700
		Ram Offset 0x181115300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.Terrain.SurfaceControlIndexes
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlIndexes
		File Offset 0x011146D0
		Ram Offset 0x1811152d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: UnityEngine.Color32
			Default Value: 
	Method: GetSurfaceIndex:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceIndex
		File Offset 0x01114570
		Ram Offset 0x181115170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
	Method: SetSurfaceIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01114630
		Ram Offset 0x181115230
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
		File Offset 0x01114460
		Ram Offset 0x181115060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfaceIndex
			Type: System.Nullable`1<ProjectM.Terrain.SurfaceIndex>
			Default Value: 
	Method: FromInt:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlIndexes
		File Offset 0x01114530
		Ram Offset 0x181115130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packedData
			Type: System.Int32
			Default Value: 
	Method: IsAdditive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01114610
		Ram Offset 0x181115210
		Virtual Method Slot: 65535
