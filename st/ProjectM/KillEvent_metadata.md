Type: ProjectM.Network.KillEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Who
		Type: ProjectM.Network.KillWho
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Filter
		Type: ProjectM.Network.KillWhoFilter
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UserNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DF9B0
		Ram Offset 0x1849e05b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DF920
		Ram Offset 0x1849e0520
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 