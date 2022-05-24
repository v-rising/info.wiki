Type: ProjectM.Network.RepairItemEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Workstation
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Inventory
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Slot
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BF7B0
		Ram Offset 0x1825c09b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BF720
		Ram Offset 0x1825c0920
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 