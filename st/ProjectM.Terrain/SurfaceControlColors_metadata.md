Type: ProjectM.Terrain.SurfaceControlColors:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: Color
		Type: UnityEngine.Color32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: op_Implicit:
		Accessibility: Public
		Return Type: UnityEngine.Color32
		File Offset 0x0076A580
		Ram Offset 0x18076b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.Terrain.SurfaceControlColors
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlColors
		File Offset 0x0076A580
		Ram Offset 0x18076b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: UnityEngine.Color32
			Default Value: 
	Method: GetDominantChannelIndex:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x01114350
		Ram Offset 0x181114f50
		Virtual Method Slot: 65535

	Method: GetWeakestChannel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x01114420
		Ram Offset 0x181115020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeEmptyChannels
			Type: System.Boolean
			Default Value: 
	Method: GetChannelWeight:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x01114320
		Ram Offset 0x181114f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
	Method: SetChannelValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01114430
		Ram Offset 0x181115030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Byte
			Default Value: 
	Method: CreateChannelWeight:
		Accessibility: Public
		Return Type: UnityEngine.Color32
		File Offset 0x01114250
		Ram Offset 0x181114e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Byte
			Default Value: 
	Method: FromInt:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlColors
		File Offset 0x01114310
		Ram Offset 0x181114f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packedData
			Type: System.Int32
			Default Value: 