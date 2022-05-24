Type: ProjectM.CreateDropTableItemsJob:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.CreateDropTableItemsJob/IncreasedMagicFindChanceKey

	Field: GetItemDropGroupBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.ItemDataDropGroupBuffer>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GetDropTableDataBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.DropTableDataBuffer>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ItemGroupHashLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: DropTableDataHashLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: PrefabLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ItemDataLookup
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData>
		Offset in Defining Type: 0x98
		Has Default: False

	Method: ExecuteDropOnGround:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A27130
		Ram Offset 0x184a27d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relicsDroppedBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped>
			Default Value: 
		Parameter 1:
			Name: dropTablesBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>
			Default Value: 
		Parameter 2:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: serverGameSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 4:
			Name: dropTrigger
			Type: ProjectM.DropTriggerType
			Default Value: 
		Parameter 5:
			Name: dropOwner
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ExecuteDropInInventory:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A26E20
		Ram Offset 0x184a27a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relicsDroppedBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: dropTablesBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>
			Default Value: 
		Parameter 5:
			Name: serverGameSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 6:
			Name: dropTrigger
			Type: ProjectM.DropTriggerType
			Default Value: 
	Method: DoDrop:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A26A10
		Ram Offset 0x184a27610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relicSpawnType
			Type: ProjectM.RelicSpawnType
			Default Value: 
		Parameter 1:
			Name: relicsDroppedBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped>
			Default Value: 
		Parameter 2:
			Name: dropTablesBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>
			Default Value: 
		Parameter 3:
			Name: dropTrigger
			Type: ProjectM.DropTriggerType
			Default Value: 
		Parameter 4:
			Name: droppedItems
			Type: Unity.Collections.NativeList`1<ProjectM.DropItemInfo>
			Default Value: 
	Method: TryGetItemFromGroup:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A27610
		Ram Offset 0x184a28210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: itemGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: quantity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: type
			Type: ProjectM.DropItemType
			Default Value: 