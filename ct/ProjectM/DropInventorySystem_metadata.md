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
		File Offset 0x02436DE0
		Ram Offset 0x182437fe0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02436FB0
		Ram Offset 0x1824381b0
		Virtual Method Slot: 13

	Method: DropItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02436720
		Ram Offset 0x182437920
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02436930
		Ram Offset 0x182437b30
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateDropTableItemsJob_DropOnDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x024378D0
		Ram Offset 0x182438ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateDropTableItemsJob_DropOnSalvageDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02437AD0
		Ram Offset 0x182438cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateDropTableItemsJob_DestroyInventoryOnDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02437700
		Ram Offset 0x182438900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnDestroy_RunWithoutJobSystem_00000BBA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02436890
		Ram Offset 0x182437a90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnSalvageDestroy_RunWithoutJobSystem_00000BC3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024368E0
		Ram Offset 0x182437ae0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DestroyInventoryOnDestroy_RunWithoutJobSystem_00000BCC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02436840
		Ram Offset 0x182437a40
		Virtual Method Slot: 65535
