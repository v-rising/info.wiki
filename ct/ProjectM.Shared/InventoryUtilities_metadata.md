Type: ProjectM.InventoryUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.InventoryUtilities/SlotEntryThing

	Method: TryGetInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D9600
		Ram Offset 0x1833da800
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
		File Offset 0x033D93B0
		Ram Offset 0x1833da5b0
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
		File Offset 0x033D9B80
		Ram Offset 0x1833dad80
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
		File Offset 0x033D9480
		Ram Offset 0x1833da680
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
		File Offset 0x033D9AA0
		Ram Offset 0x1833daca0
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
		File Offset 0x033D9550
		Ram Offset 0x1833da750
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
		File Offset 0x033D92E0
		Ram Offset 0x1833da4e0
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
		File Offset 0x033D9750
		Ram Offset 0x1833da950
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
		File Offset 0x033D9140
		Ram Offset 0x1833da340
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
		File Offset 0x033D98C0
		Ram Offset 0x1833daac0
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
		File Offset 0x033D91E0
		Ram Offset 0x1833da3e0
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
		File Offset 0x033D6E30
		Ram Offset 0x1833d8030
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
		File Offset 0x033D6DB0
		Ram Offset 0x1833d7fb0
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
		File Offset 0x033D7F10
		Ram Offset 0x1833d9110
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
		File Offset 0x033D81E0
		Ram Offset 0x1833d93e0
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
		File Offset 0x033D7C30
		Ram Offset 0x1833d8e30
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
		File Offset 0x033D7750
		Ram Offset 0x1833d8950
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
		File Offset 0x033D6AA0
		Ram Offset 0x1833d7ca0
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
		File Offset 0x033DA270
		Ram Offset 0x1833db470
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
		File Offset 0x033DA030
		Ram Offset 0x1833db230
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
		File Offset 0x033D6630
		Ram Offset 0x1833d7830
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
		File Offset 0x033D7320
		Ram Offset 0x1833d8520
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
		File Offset 0x033D8780
		Ram Offset 0x1833d9980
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
		File Offset 0x033D8630
		Ram Offset 0x1833d9830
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
		File Offset 0x033D86C0
		Ram Offset 0x1833d98c0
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
		File Offset 0x033D82D0
		Ram Offset 0x1833d94d0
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
		File Offset 0x033D8370
		Ram Offset 0x1833d9570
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
		File Offset 0x033D8440
		Ram Offset 0x1833d9640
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
		File Offset 0x033D85A0
		Ram Offset 0x1833d97a0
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
		File Offset 0x033D8210
		Ram Offset 0x1833d9410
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
		File Offset 0x033D84F0
		Ram Offset 0x1833d96f0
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
		File Offset 0x033D8850
		Ram Offset 0x1833d9a50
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
		File Offset 0x033D8A80
		Ram Offset 0x1833d9c80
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
		File Offset 0x033D8FE0
		Ram Offset 0x1833da1e0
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
		File Offset 0x033D7530
		Ram Offset 0x1833d8730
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
		File Offset 0x033D68D0
		Ram Offset 0x1833d7ad0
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
		File Offset 0x033D9D70
		Ram Offset 0x1833daf70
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
		File Offset 0x033D9E40
		Ram Offset 0x1833db040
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
		File Offset 0x033D9CE0
		Ram Offset 0x1833daee0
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
		File Offset 0x033D6FA0
		Ram Offset 0x1833d81a0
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
		File Offset 0x033D7140
		Ram Offset 0x1833d8340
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
		File Offset 0x033D7220
		Ram Offset 0x1833d8420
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
		File Offset 0x033D7090
		Ram Offset 0x1833d8290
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
		File Offset 0x033D9F70
		Ram Offset 0x1833db170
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
		File Offset 0x033D9EE0
		Ram Offset 0x1833db0e0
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
		File Offset 0x033D8F30
		Ram Offset 0x1833da130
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
		File Offset 0x033D6E30
		Ram Offset 0x1833d8030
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
		File Offset 0x033D8B70
		Ram Offset 0x1833d9d70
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
		File Offset 0x033D8BC0
		Ram Offset 0x1833d9dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: IsInventoryFull:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D8DA0
		Ram Offset 0x1833d9fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: IsInventoryFull:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033D8D50
		Ram Offset 0x1833d9f50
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
		File Offset 0x033D6EE0
		Ram Offset 0x1833d80e0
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
		File Offset 0x033D72F0
		Ram Offset 0x1833d84f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryTarget
			Type: Unity.Entities.Entity
			Default Value: 