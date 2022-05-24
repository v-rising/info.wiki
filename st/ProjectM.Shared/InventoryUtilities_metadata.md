Type: ProjectM.InventoryUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.InventoryUtilities/SlotEntryThing

	Method: TryGetInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2DE0
		Ram Offset 0x1818b39e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientGameManager
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2B90
		Ram Offset 0x1818b3790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientGameManager
			Type: ProjectM.Scripting.ClientGameManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B3360
		Ram Offset 0x1818b3f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverGameManager
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2C60
		Ram Offset 0x1818b3860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverGameManager
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B3280
		Ram Offset 0x1818b3e80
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
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryWithoutCopy:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2D30
		Ram Offset 0x1818b3930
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
	Method: TryGetInventoryEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2AC0
		Ram Offset 0x1818b36c0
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
			Name: inventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2F30
		Ram Offset 0x1818b3b30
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
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2920
		Ram Offset 0x1818b3520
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
			Name: inventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B30A0
		Ram Offset 0x1818b3ca0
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
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: TryGetInventoryEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B29C0
		Ram Offset 0x1818b35c0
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
			Name: inventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetItemAmount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0610
		Ram Offset 0x1818b1210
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
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetItemAmount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0590
		Ram Offset 0x1818b1190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: HasItemInInventory2:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B16F0
		Ram Offset 0x1818b22f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: workstation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: HasItemInInventory2:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B19C0
		Ram Offset 0x1818b25c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: workstation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: HasFreeStackSpaceOfType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1410
		Ram Offset 0x1818b2010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: HasFreeStackSpaceForItems:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B0F30
		Ram Offset 0x1818b1b30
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
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: items
			Type: Unity.Collections.NativeArray`1<ProjectM.RecipeOutputBuffer>
			Default Value: 
	Method: GetFreeStacksOfType:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0280
		Ram Offset 0x1818b0e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 3:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: WorkstationHasRecipe:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x018B3A50
		Ram Offset 0x1818b4650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: targetWorkStation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: getOutputItems
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer>
			Default Value: 
		Parameter 5:
			Name: recipe
			Type: System.Nullable`1<ProjectM.RecipeData>
			Default Value: 
	Method: WorkstationHasRecipeWithoutFromEntity:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x018B3810
		Ram Offset 0x1818b4410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: targetWorkStation
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: recipe
			Type: System.Nullable`1<ProjectM.RecipeData>
			Default Value: 
	Method: CanCraftRecipe:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018AFE10
		Ram Offset 0x1818b0a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recipeHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RecipeData>
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 3:
			Name: recipeGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 1
	Method: GetMatchingRecipe:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x018B0B00
		Ram Offset 0x1818b1700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: recipies
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer>
			Default Value: 
		Parameter 2:
			Name: recipeHashLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RecipeData>
			Default Value: 
		Parameter 3:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 4:
			Name: resourceMultiplier
			Type: System.Single
			Default Value: 1
		Parameter 5:
			Name: servants
			Type: System.Nullable`1<ProjectM.StationServants>
			Default Value: 
		Parameter 6:
			Name: debugProgression
			Type: System.Boolean
			Default Value: False
		Parameter 7:
			Name: skipItemRequirement
			Type: System.Boolean
			Default Value: False
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1F60
		Ram Offset 0x1818b2b60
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
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1E10
		Ram Offset 0x1818b2a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1EA0
		Ram Offset 0x1818b2aa0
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
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1AB0
		Ram Offset 0x1818b26b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1B50
		Ram Offset 0x1818b2750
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
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1C20
		Ram Offset 0x1818b2820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1D80
		Ram Offset 0x1818b2980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B19F0
		Ram Offset 0x1818b25f0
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
	Method: HasItemInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B1CD0
		Ram Offset 0x1818b28d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasItemOfCategory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2030
		Ram Offset 0x1818b2c30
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
			Name: itemCategory
			Type: ProjectM.ItemCategory
			Default Value: 
	Method: HasItemOfCategory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2260
		Ram Offset 0x1818b2e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: itemDataMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: itemCategory
			Type: ProjectM.ItemCategory
			Default Value: 
	Method: ItemOfCategoryCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B27C0
		Ram Offset 0x1818b33c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 2:
			Name: itemCategory
			Type: ProjectM.ItemCategory
			Default Value: 
		Parameter 3:
			Name: getItemData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData>
			Default Value: 
	Method: HasEmptySlots:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B0D10
		Ram Offset 0x1818b1910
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
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetFreeSlotsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B00B0
		Ram Offset 0x1818b0cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetItemAtSlot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B3550
		Ram Offset 0x1818b4150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: item
			Type: ProjectM.InventoryBuffer
			Default Value: 
	Method: TryGetItemAtSlot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B3620
		Ram Offset 0x1818b4220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: item
			Type: ProjectM.InventoryBuffer
			Default Value: 
	Method: TryGetItemAtSlot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B34C0
		Ram Offset 0x1818b40c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: slotIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: item
			Type: ProjectM.InventoryBuffer
			Default Value: 
	Method: GetItemSlot:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0780
		Ram Offset 0x1818b1380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetItemSlot:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0920
		Ram Offset 0x1818b1520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetItemSlot:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0A00
		Ram Offset 0x1818b1600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetItemSlot:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0870
		Ram Offset 0x1818b1470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetItemSlot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B3750
		Ram Offset 0x1818b4350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: slotId
			Type: System.Int32
			Default Value: 
	Method: TryGetItemSlot:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B36C0
		Ram Offset 0x1818b42c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: slotId
			Type: System.Int32
			Default Value: 
	Method: ItemCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B2710
		Ram Offset 0x1818b3310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ItemCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0610
		Ram Offset 0x1818b1210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: type
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsInventoryEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2350
		Ram Offset 0x1818b2f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsInventoryEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B23A0
		Ram Offset 0x1818b2fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: IsInventoryFull:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2580
		Ram Offset 0x1818b3180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: IsInventoryFull:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018B2530
		Ram Offset 0x1818b3130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetItemDataFromType:
		Accessibility: Public
		Return Type: ProjectM.ItemData
		File Offset 0x018B06C0
		Ram Offset 0x1818b12c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: itemLookup
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
		Parameter 2:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetItemSlots:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018B0AD0
		Ram Offset 0x1818b16d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 