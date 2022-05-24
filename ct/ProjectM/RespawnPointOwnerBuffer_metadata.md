Type: ProjectM.RespawnPointOwnerBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: RespawnPoint
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RespawnPointNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0xC
		Has Default: False
