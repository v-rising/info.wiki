Type: ProjectM.DismantleTileModelEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventWithTarget
		ProjectM.Network.INetworkEventData

	Field: Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Method: ProjectM.Network.INetworkEventWithTarget.get_Target:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00704680
		Ram Offset 0x180705280
		Virtual Method Slot: 4

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4D80
		Ram Offset 0x1849d5980
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4D10
		Ram Offset 0x1849d5910
		Virtual Method Slot: 6

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 