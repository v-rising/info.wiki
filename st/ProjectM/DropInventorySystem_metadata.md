Type: ProjectM.DropInventorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DropInventorySystem/<>c__DisplayClass7_0
		ProjectM.DropInventorySystem/<>c__DisplayClass7_1
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy
		ProjectM.DropInventorySystem/ProjectM.<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DestroyedDropTableQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DestroyInventoryOnDestroyQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerGameSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>CreateDropTableItemsJob_DropOnDestroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>CreateDropTableItemsJob_DropOnDestroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>CreateDropTableItemsJob_DropOnSalvageDestroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>CreateDropTableItemsJob_DropOnSalvageDestroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>CreateDropTableItemsJob_DestroyInventoryOnDestroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>CreateDropTableItemsJob_DestroyInventoryOnDestroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SingletonEntityQuery_RelicDropped_15
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049D6F60
		Ram Offset 0x1849d7b60
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049D7130
		Ram Offset 0x1849d7d30
		Virtual Method Slot: 13

	Method: DropItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D68A0
		Ram Offset 0x1849d74a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 2:
			Name: itemHash
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049D6AB0
		Ram Offset 0x1849d76b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateDropTableItemsJob_DropOnDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049D7A50
		Ram Offset 0x1849d8650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateDropTableItemsJob_DropOnSalvageDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049D7C50
		Ram Offset 0x1849d8850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateDropTableItemsJob_DestroyInventoryOnDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049D7880
		Ram Offset 0x1849d8480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy_RunWithoutJobSystem_00000BBA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D6A10
		Ram Offset 0x1849d7610
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy_RunWithoutJobSystem_00000BC3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D6A60
		Ram Offset 0x1849d7660
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy_RunWithoutJobSystem_00000BCC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D69C0
		Ram Offset 0x1849d75c0
		Virtual Method Slot: 65535
