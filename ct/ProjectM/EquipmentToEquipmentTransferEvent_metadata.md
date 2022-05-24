Type: ProjectM.Network.EquipmentToEquipmentTransferEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: ToEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EquipmentType
		Type: ProjectM.EquipmentType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ServantToCharacter
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02509620
		Ram Offset 0x18250a820
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025095A0
		Ram Offset 0x18250a7a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 