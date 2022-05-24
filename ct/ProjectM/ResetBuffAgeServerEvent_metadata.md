Type: ProjectM.Network.ResetBuffAgeServerEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Field: BuffNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C37B0
		Ram Offset 0x1825c49b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C3740
		Ram Offset 0x1825c4940
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 