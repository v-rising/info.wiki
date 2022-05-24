Type: ProjectM.DropUtils:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x6EC3C
		Has Default: False

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024F3490
		Ram Offset 0x1824f4690
		Virtual Method Slot: 65535

	Method: DropInInventory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F2CE0
		Ram Offset 0x1824f3ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: dropInInventoryData
			Type: ProjectM.DropInInventoryOnSpawn
			Default Value: 
		Parameter 3:
			Name: dropTables
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>
			Default Value: 
		Parameter 4:
			Name: itemGroupHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
			Default Value: 
		Parameter 5:
			Name: dropTableDataHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.DropTableData>
			Default Value: 
		Parameter 6:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 7:
			Name: serverGameSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
	Method: DoDrops:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F2A80
		Ram Offset 0x1824f3c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: dropTableDataHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.DropTableData>
			Default Value: 
		Parameter 2:
			Name: itemGroupHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
			Default Value: 
		Parameter 3:
			Name: dropTablesBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>
			Default Value: 
		Parameter 4:
			Name: dropTrigger
			Type: ProjectM.DropTriggerType
			Default Value: 
		Parameter 5:
			Name: droppedItems
			Type: Unity.Collections.NativeList`1<ProjectM.DropItemInfo>
			Default Value: 
	Method: GetItemsFromDropTable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F3030
		Ram Offset 0x1824f4230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 1:
			Name: droppedItems
			Type: Unity.Collections.NativeList`1<ProjectM.DropItemInfo>
			Default Value: 
		Parameter 2:
			Name: tableDataBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer>
			Default Value: 
	Method: DoDrop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024F2740
		Ram Offset 0x1824f3940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemGroupHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
			Default Value: 
		Parameter 2:
			Name: droppedItems
			Type: Unity.Collections.NativeList`1<ProjectM.DropItemInfo>
			Default Value: 
		Parameter 3:
			Name: tableDataBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer>
			Default Value: 
		Parameter 4:
			Name: dropVarianceMin
			Type: System.Single
			Default Value: 1
		Parameter 5:
			Name: dropVarianceMax
			Type: System.Single
			Default Value: 1
		Parameter 6:
			Name: random
			Type: System.Nullable`1<Unity.Mathematics.Random>
			Default Value: 
	Method: TryGetItemFromGroup:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x024F3110
		Ram Offset 0x1824f4310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemGroupHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
			Default Value: 
		Parameter 2:
			Name: groupGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: itemGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: quantity
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: type
			Type: ProjectM.DropItemType
			Default Value: 