Type: ProjectM.InventoryBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: ItemEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ItemType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Stacks
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MaxStacksOverride
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False
