Type: ProjectM.Network.CharacterRespawnEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: SpawnLocationType
		Type: ProjectM.Network.SpawnLocationType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpawnOptionIndex
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnLocationIcon
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0910
		Ram Offset 0x1849b1510
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049B0880
		Ram Offset 0x1849b1480
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 