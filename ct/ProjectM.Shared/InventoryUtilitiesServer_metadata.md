Type: ProjectM.InventoryUtilitiesServer:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.InventoryUtilitiesServer/InventoryBufferComparer
		ProjectM.InventoryUtilitiesServer/DropItemPreparationResult
		ProjectM.InventoryUtilitiesServer/InventoryIndexByAmount
		ProjectM.InventoryUtilitiesServer/InventoryIndexByAmountSorter

	Method: TryGetInventoryBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2AA0
		Ram Offset 0x1833d3ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2900
		Ram Offset 0x1833d3b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getInventoryBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: getInventoryOwner
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner>
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: inventory
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2B40
		Ram Offset 0x1833d3d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getInventoryBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: ProjectM.InventoryOwner
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: inventory
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: InstantiateInventory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D0BD0
		Ram Offset 0x1833d1dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: slots
			Type: System.Int32
			Default Value: 
	Method: TryAddItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D19A0
		Ram Offset 0x1833d2ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: itemStacks
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: remainingStacks
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: newEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: previousItemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: startIndex
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 9:
			Name: onlyFillEmptySlots
			Type: System.Boolean
			Default Value: False
		Parameter 10:
			Name: onlyCheckOneSlot
			Type: System.Boolean
			Default Value: False
		Parameter 11:
			Name: dropRemainder
			Type: System.Boolean
			Default Value: False
	Method: CreateInventoryChangedEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D0810
		Ram Offset 0x1833d1a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stackDiff
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: changeType
			Type: ProjectM.InventoryChangedEventType
			Default Value: 
	Method: CreateInventoryChangedEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D0750
		Ram Offset 0x1833d1950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stackDiff
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: changeType
			Type: ProjectM.InventoryChangedEventType
			Default Value: 
	Method: CreateDropItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033D00E0
		Ram Offset 0x1833d12e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: previousItemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TrySmartMergeInventories:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D49D0
		Ram Offset 0x1833d5bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: fromInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: toInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: movedAny
			Type: System.Boolean
			Default Value: 
	Method: TryMergeInventories:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2C70
		Ram Offset 0x1833d3e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: fromInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: toInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: stacksTransferred
			Type: System.Int32
			Default Value: 
	Method: TrySortInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D4DA0
		Ram Offset 0x1833d5fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryMoveItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2F30
		Ram Offset 0x1833d4130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: fromInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: fromSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: toInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: movedSomeStacks
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: toSlotIndex
			Type: System.Int32
			Default Value: -1
	Method: Internal_TryAddItemAtSlot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033D0CC0
		Ram Offset 0x1833d1ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 2:
			Name: restrictedInventory
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer>
			Default Value: 
		Parameter 3:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: itemData
			Type: ProjectM.ItemData
			Default Value: 
		Parameter 5:
			Name: emptyIndex
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: maxStacks
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: onlyFillEmptySlots
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: stacksToAdd
			Type: System.Int32
			Default Value: 
		Parameter 9:
			Name: previousItemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 10:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAddOrEquipItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2120
		Ram Offset 0x1833d3320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: itemStacks
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: remainingStacks
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: previousItemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: startIndex
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 8:
			Name: onlyFillEmptySlots
			Type: System.Boolean
			Default Value: False
		Parameter 9:
			Name: onlyCheckOneSlot
			Type: System.Boolean
			Default Value: False
		Parameter 10:
			Name: dropRemainder
			Type: System.Boolean
			Default Value: False
	Method: CreateInventoryItemEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x033D0930
		Ram Offset 0x1833d1b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CreateInventoryItemEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x033D0A90
		Ram Offset 0x1833d1c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryRemoveItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D44C0
		Ram Offset 0x1833d56c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: TryUnequipAndAddItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D5240
		Ram Offset 0x1833d6440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: toSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: item
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
	Method: TryUnequipAndAddServantItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D54E0
		Ram Offset 0x1833d66e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: toSlotIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: item
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
	Method: TryUnequipItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D5900
		Ram Offset 0x1833d6b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: item
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
	Method: TryUnequipServantItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D5D80
		Ram Offset 0x1833d6f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: item
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
	Method: TryUnequipItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D5B40
		Ram Offset 0x1833d6d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
	Method: UnequipItem:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033D5EF0
		Ram Offset 0x1833d70f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
		Parameter 3:
			Name: success
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: equipment
			Type: ProjectM.Equipment
			Default Value: 
		Parameter 5:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: UnequipServantItem:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033D6300
		Ram Offset 0x1833d7500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: commandBuffer
			Type: System.Nullable`1<EntityCommandBufferSafe>
			Default Value: 
		Parameter 3:
			Name: success
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: equipment
			Type: ProjectM.ServantEquipment
			Default Value: 
		Parameter 5:
			Name: equipmentType
			Type: ProjectM.EquipmentType
			Default Value: 
	Method: TryDropItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2720
		Ram Offset 0x1833d3920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 2:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: TryDropRandomItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D2810
		Ram Offset 0x1833d3a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 2:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 6:
			Name: stacks
			Type: System.Int32
			Default Value: 0
	Method: CreateDroppedItemEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D0530
		Ram Offset 0x1833d1730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 2:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: stacks
			Type: System.Int32
			Default Value: 0
	Method: CreateDroppedItemEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D0200
		Ram Offset 0x1833d1400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 2:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: stacks
			Type: System.Int32
			Default Value: 0
	Method: TryPrepareDropItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D3940
		Ram Offset 0x1833d4b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: result
			Type: ProjectM.InventoryUtilitiesServer/DropItemPreparationResult
			Default Value: 
	Method: TryPrepareDropRandomItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D3C30
		Ram Offset 0x1833d4e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 5:
			Name: result
			Type: ProjectM.InventoryUtilitiesServer/DropItemPreparationResult
			Default Value: 
	Method: CreateDroppedItemEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033D0390
		Ram Offset 0x1833d1590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 2:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: preparationResult
			Type: ProjectM.InventoryUtilitiesServer/DropItemPreparationResult
			Default Value: 
	Method: CreateDroppedItemEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033D05C0
		Ram Offset 0x1833d17c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 2:
			Name: itemDataLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: preparationResult
			Type: ProjectM.InventoryUtilitiesServer/DropItemPreparationResult
			Default Value: 
	Method: RemoveItemGetRemainder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D16D0
		Ram Offset 0x1833d28d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: remainder
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: destroyItem
			Type: System.Boolean
			Default Value: True
	Method: RemoveItemGetRemainder:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033D10A0
		Ram Offset 0x1833d22a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: remainder
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: destroyItem
			Type: System.Boolean
			Default Value: True
	Method: TryRemoveItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D4310
		Ram Offset 0x1833d5510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: deleteIfNoStacks
			Type: System.Boolean
			Default Value: True
	Method: TryRemoveItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D4830
		Ram Offset 0x1833d5a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: deleteIfNoStacks
			Type: System.Boolean
			Default Value: True
	Method: TryRemoveItemAtIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D4070
		Ram Offset 0x1833d5270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: deleteIfNoStacks
			Type: System.Boolean
			Default Value: True
	Method: SplitItemStacks:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D1710
		Ram Offset 0x1833d2910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: ClearSlot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CFC60
		Ram Offset 0x1833d0e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: ClearSlot:
		Accessibility: Public
		Return Type: ProjectM.InventoryBuffer
		File Offset 0x033CFE20
		Ram Offset 0x1833d1020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: item
			Type: ProjectM.InventoryBuffer
			Default Value: 
	Method: CopyInventory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CFEF0
		Ram Offset 0x1833d10f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 