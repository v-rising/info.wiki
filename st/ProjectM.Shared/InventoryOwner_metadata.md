Type: ProjectM.InventoryOwner:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Slots
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ExternalInventoryEntityPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ExternalInventoryEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x8
		Has Default: False
