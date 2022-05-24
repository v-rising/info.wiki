Type: ProjectM.UI.CharacterHUDBinderSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance
		ProjectM.UI.CharacterHUDBinderSystem/EntityWithBloodRage
		ProjectM.UI.CharacterHUDBinderSystem/EntityWithModifiableHud
		ProjectM.UI.CharacterHUDBinderSystem/AbsorbArrays
		ProjectM.UI.CharacterHUDBinderSystem/GetDataJob
		ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0
		ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass18_0
		ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass19_0
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_SetName
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetHideTargetHUDBuffs
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetBloodRageBuffs
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob0
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_UpdateEntries_LambdaJob1
		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance

	Field: EntriesParent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AbsorbBuffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Entries
		Type: Unity.Collections.NativeList`1<ProjectM.UI.CharacterHUDEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _EntitiesWithHideHudBuffs
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _EntitiesWithBloodRage
		Type: Unity.Collections.NativeList`1<ProjectM.UI.CharacterHUDBinderSystem/EntityWithBloodRage>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _EntitiesWithModifiableHud
		Type: Unity.Collections.NativeList`1<ProjectM.UI.CharacterHUDBinderSystem/EntityWithModifiableHud>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _NewEntryPrefabCount
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ExistingPrefabCount
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _HUDsToDestroy
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>SetName_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>SetName_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>GetHideTargetHUDBuffs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>GetHideTargetHUDBuffs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>GetBloodRageBuffs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>GetBloodRageBuffs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>GetModifyTargetHUDHeightBuffs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>GetModifyTargetHUDHeightBuffs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>UpdateEntries_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>UpdateEntries_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>UpdateEntries_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x130
		Has Default: False

	Field: <>UpdateEntries_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <>CheckIfDeallocateHudCacheInstance_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>CheckIfDeallocateHudCacheInstance_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x158
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0270B330
		Ram Offset 0x18270c530
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0270B760
		Ram Offset 0x18270c960
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0270B920
		Ram Offset 0x18270cb20
		Virtual Method Slot: 13

	Method: UpdateBindings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270C450
		Ram Offset 0x18270d650
		Virtual Method Slot: 65535

	Method: UpdateEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270D8A0
		Ram Offset 0x18270eaa0
		Virtual Method Slot: 65535

	Method: UpdateHUDInstances:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270DCA0
		Ram Offset 0x18270eea0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0270A480
		Ram Offset 0x18270b680
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetName_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270BF60
		Ram Offset 0x18270d160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetHideTargetHUDBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270BC40
		Ram Offset 0x18270ce40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetBloodRageBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270BAB0
		Ram Offset 0x18270ccb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetModifyTargetHUDHeightBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270BDD0
		Ram Offset 0x18270cfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateEntries_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270C130
		Ram Offset 0x18270d330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateEntries_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270C2C0
		Ram Offset 0x18270d4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCheckIfDeallocateHudCacheInstance_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0270B950
		Ram Offset 0x18270cb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SetName_RunWithoutJobSystem_00000383$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A390
		Ram Offset 0x18270b590
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetHideTargetHUDBuffs_RunWithoutJobSystem_0000038C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A2F0
		Ram Offset 0x18270b4f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetBloodRageBuffs_RunWithoutJobSystem_00000395$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A2A0
		Ram Offset 0x18270b4a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetModifyTargetHUDHeightBuffs_RunWithoutJobSystem_0000039E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A340
		Ram Offset 0x18270b540
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateEntries_LambdaJob0_RunWithoutJobSystem_000003A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A3E0
		Ram Offset 0x18270b5e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateEntries_LambdaJob1_RunWithoutJobSystem_000003B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A430
		Ram Offset 0x18270b630
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CheckIfDeallocateHudCacheInstance_RunWithoutJobSystem_000003B9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270A250
		Ram Offset 0x18270b450
		Virtual Method Slot: 65535
