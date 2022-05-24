Type: ProjectM.Network.EquipServantItemFromInventoryEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: FromInventory
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ToEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3CE30
		Ram Offset 0x184a3da30
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A3CDB0
		Ram Offset 0x184a3d9b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 