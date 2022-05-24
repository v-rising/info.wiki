Type: ProjectM.ItemData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ItemTypeGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DropItemPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MaxStacks
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DropItemArc
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ItemType
		Type: ProjectM.ItemType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RemoveOnConsume
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ItemCategory
		Type: ProjectM.ItemCategory
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SilverValue
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_SoulBound:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DA5610
		Ram Offset 0x180da6210
		Virtual Method Slot: 65535

	Method: get_BloodBound:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DA5600
		Ram Offset 0x180da6200
		Virtual Method Slot: 65535
