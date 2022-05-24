Type: ProjectM.BuildTileModelEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: PrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpawnTranslation
		Type: Unity.Transforms.Translation
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnTileRotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TransformedEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFC750
		Ram Offset 0x181dfd950
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFC680
		Ram Offset 0x181dfd880
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 