Type: ProjectM.InventoryChangedEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Item
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Stacks
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ChangeType
		Type: ProjectM.InventoryChangedEventType
		Offset in Defining Type: 0x10
		Has Default: False
