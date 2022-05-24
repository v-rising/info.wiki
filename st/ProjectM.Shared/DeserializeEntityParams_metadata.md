Type: ProjectM.Network.DeserializeEntityParams:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: UserChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: NetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: NetworkSnapshot
		Type: ProjectM.Network.NetworkSnapshot
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WeakRefTracker
		Type: ProjectM.Network.WeakRefTracker
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FF9440
		Ram Offset 0x181ffa040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 3:
			Name: networkSnapshot
			Type: ProjectM.Network.NetworkSnapshot
			Default Value: 
		Parameter 4:
			Name: weakRefTracker
			Type: ProjectM.Network.WeakRefTracker
			Default Value: 