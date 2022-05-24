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
		File Offset 0x00D1B5C0
		Ram Offset 0x180d1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: ProjectM.Terrain.SurfaceControlColors
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SurfaceControlColors
		File Offset 0x00D1B5C0
		Ram Offset 0x180d1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: UnityEngine.Color32
			Default Value: 
	Method: GetDominantChannelIndex:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x02A257F0
		Ram Offset 0x182a269f0
		Virtual Method Slot: 65535

	Method: GetWeakestChannel:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x02A258C0
		Ram Offset 0x182a26ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: includeEmptyChannels
			Type: System.Boolean
			Default Value: 
	Method: GetChannelWeight:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x02A257C0
		Ram Offset 0x182a269c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelIndex
			Type: System.Byte
			Default Value: 
	Method: SetChannelValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A258D0
		Ram Offset 0x182a26ad0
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
		File Offset 0x02A256F0
		Ram Offset 0x182a268f0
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
		File Offset 0x02A257B0
		Ram Offset 0x182a269b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: packedData
			Type: System.Int32
			Default Value: 