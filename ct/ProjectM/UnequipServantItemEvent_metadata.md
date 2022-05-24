Type: ProjectM.Network.UnequipServantItemEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: EquipmentType
		Type: ProjectM.EquipmentType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FromEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ToInventory
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ToSlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC22A0
		Ram Offset 0x181dc34a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC2210
		Ram Offset 0x181dc3410
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 