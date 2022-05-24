Type: ProjectM.Network.MoveItemBetweenInventoriesEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: FromInventory
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FromSlot
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ToInventory
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ToSlot
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: TransferMethod
		Type: ProjectM.Network.ItemTransferMethod
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D5EB0
		Ram Offset 0x1835d70b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D5E10
		Ram Offset 0x1835d7010
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 