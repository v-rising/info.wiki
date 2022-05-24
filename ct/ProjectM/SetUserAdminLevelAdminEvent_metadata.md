Type: ProjectM.Network.SetUserAdminLevelAdminEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: UserNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AdminLevel
		Type: ProjectM.AdminLevel
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131F40
		Ram Offset 0x182133140
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02131EC0
		Ram Offset 0x1821330c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 