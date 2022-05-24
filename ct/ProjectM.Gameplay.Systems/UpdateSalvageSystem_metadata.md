Type: ProjectM.UpdateSalvageSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateSalvageSystem/<>c__DisplayClass3_0
		ProjectM.UpdateSalvageSystem/ProjectM.<>c__DisplayClass_UpdateSalvage

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>UpdateSalvage_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>UpdateSalvage_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02904650
		Ram Offset 0x182905850
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029046F0
		Ram Offset 0x1829058f0
		Virtual Method Slot: 13

	Method: GetItemFromInventory:
		Accessibility: Private
		Return Type: ProjectM.InventoryBuffer
		File Offset 0x02904280
		Ram Offset 0x182905480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputInventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: prevItem
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetFirstItem:
		Accessibility: Private
		Return Type: ProjectM.InventoryBuffer
		File Offset 0x02903F20
		Ram Offset 0x182905120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 1:
			Name: prefabMapping
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: itemMultiplier
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: outputInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: outputItemsArrayFirst
			Type: Unity.Collections.NativeList`1<ProjectM.RecipeOutputBuffer>
			Default Value: 
		Parameter 5:
			Name: containerFull
			Type: System.Boolean
			Default Value: 
	Method: CanSalvageThisItem:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02903BC0
		Ram Offset 0x182904dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isRecipe
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: bufferEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: salvageData
			Type: ProjectM.Shared.Salvageable
			Default Value: 
		Parameter 4:
			Name: itemMultiplier
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: outputInventoryEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: outputItemsArray
			Type: Unity.Collections.NativeList`1<ProjectM.RecipeOutputBuffer>
			Default Value: 
		Parameter 7:
			Name: containerFull
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02904480
		Ram Offset 0x182905680
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateSalvage_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02904870
		Ram Offset 0x182905a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 