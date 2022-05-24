Type: ProjectM.Network.VivoxServerChannelEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Field: Token
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Channel
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x200
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6AE30
		Ram Offset 0x184a6ba30
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6ACB0
		Ram Offset 0x184a6b8b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 