Type: ProjectM.Network.DestroyedEntity:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: NetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: UsersToSendTo
		Type: ProjectM.Network.UserBitMask128
		Offset in Defining Type: 0xC
		Has Default: False
