Type: ProjectM.Network.ChatMessageServerEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: TimeUTC
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MessageType
		Type: ProjectM.Network.ServerChatMessageType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: MessageText
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FromUser
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x20C
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0D20
		Ram Offset 0x1849b1920
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0C20
		Ram Offset 0x1849b1820
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 