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
		File Offset 0x018AC280
		Ram Offset 0x1818ace80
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
		File Offset 0x018AC0E0
		Ram Offset 0x1818acce0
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
		File Offset 0x018AC320
		Ram Offset 0x1818acf20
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
		File Offset 0x018AA3B0
		Ram Offset 0x1818aafb0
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
		File Offset 0x018AB180
		Ram Offset 0x1818abd80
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
		File Offset 0x018A9FF0
		Ram Offset 0x1818aabf0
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
		File Offset 0x018A9F30
		Ram Offset 0x1818aab30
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
		File Offset 0x018A98C0
		Ram Offset 0x1818aa4c0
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
		File Offset 0x018AE1B0
		Ram Offset 0x1818aedb0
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
		File Offset 0x018AC450
		Ram Offset 0x1818ad050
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
		File Offset 0x018AE580
		Ram Offset 0x1818af180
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
		File Offset 0x018AC710
		Ram Offset 0x1818ad310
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
		File Offset 0x018AA4A0
		Ram Offset 0x1818ab0a0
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
		File Offset 0x018AB900
		Ram Offset 0x1818ac500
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
		File Offset 0x018AA110
		Ram Offset 0x1818aad10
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
		File Offset 0x018AA270
		Ram Offset 0x1818aae70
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
		File Offset 0x018ADCA0
		Ram Offset 0x1818ae8a0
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
		File Offset 0x018AEA20
		Ram Offset 0x1818af620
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
		File Offset 0x018AECC0
		Ram Offset 0x1818af8c0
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
		File Offset 0x018AF0E0
		Ram Offset 0x1818afce0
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
		File Offset 0x018AF560
		Ram Offset 0x1818b0160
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
		File Offset 0x018AF320
		Ram Offset 0x1818aff20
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
		File Offset 0x018AF6D0
		Ram Offset 0x1818b02d0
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
		File Offset 0x018AFAE0
		Ram Offset 0x1818b06e0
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
		File Offset 0x018ABF00
		Ram Offset 0x1818acb00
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
		File Offset 0x018ABFF0
		Ram Offset 0x1818acbf0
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
		File Offset 0x018A9D10
		Ram Offset 0x1818aa910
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
		File Offset 0x018A99E0
		Ram Offset 0x1818aa5e0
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
		File Offset 0x018AD120
		Ram Offset 0x1818add20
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
		File Offset 0x018AD410
		Ram Offset 0x1818ae010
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
		File Offset 0x018A9B70
		Ram Offset 0x1818aa770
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
		File Offset 0x018A9DA0
		Ram Offset 0x1818aa9a0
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
		File Offset 0x018AAEB0
		Ram Offset 0x1818abab0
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
		File Offset 0x018AA880
		Ram Offset 0x1818ab480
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
		File Offset 0x018ADAF0
		Ram Offset 0x1818ae6f0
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
		File Offset 0x018AE010
		Ram Offset 0x1818aec10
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
		File Offset 0x018AD850
		Ram Offset 0x1818ae450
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
		File Offset 0x018AAEF0
		Ram Offset 0x1818abaf0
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
		File Offset 0x018A9440
		Ram Offset 0x1818aa040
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
		File Offset 0x018A9600
		Ram Offset 0x1818aa200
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
		File Offset 0x018A96D0
		Ram Offset 0x1818aa2d0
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