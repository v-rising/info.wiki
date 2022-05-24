Type: ProjectM.Network.ChatMessageEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: MessageType
		Type: ProjectM.Network.ChatMessageType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MessageText
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ReceiverEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x204
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0B20
		Ram Offset 0x1849b1720
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0A20
		Ram Offset 0x1849b1620
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 