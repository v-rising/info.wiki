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
		File Offset 0x00EE1080
		Ram Offset 0x180ee1c80
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE14B0
		Ram Offset 0x180ee20b0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EE1670
		Ram Offset 0x180ee2270
		Virtual Method Slot: 13

	Method: UpdateBindings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EE21A0
		Ram Offset 0x180ee2da0
		Virtual Method Slot: 65535

	Method: UpdateEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EE35F0
		Ram Offset 0x180ee41f0
		Virtual Method Slot: 65535

	Method: UpdateHUDInstances:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EE39F0
		Ram Offset 0x180ee45f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00EE01D0
		Ram Offset 0x180ee0dd0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSetName_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE1CB0
		Ram Offset 0x180ee28b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetHideTargetHUDBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE1990
		Ram Offset 0x180ee2590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetBloodRageBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE1800
		Ram Offset 0x180ee2400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetModifyTargetHUDHeightBuffs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE1B20
		Ram Offset 0x180ee2720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateEntries_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE1E80
		Ram Offset 0x180ee2a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateEntries_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE2010
		Ram Offset 0x180ee2c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCheckIfDeallocateHudCacheInstance_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EE16A0
		Ram Offset 0x180ee22a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SetName_RunWithoutJobSystem_00000383$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE00E0
		Ram Offset 0x180ee0ce0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetHideTargetHUDBuffs_RunWithoutJobSystem_0000038C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE0040
		Ram Offset 0x180ee0c40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetBloodRageBuffs_RunWithoutJobSystem_00000395$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDFFF0
		Ram Offset 0x180ee0bf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GetModifyTargetHUDHeightBuffs_RunWithoutJobSystem_0000039E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE0090
		Ram Offset 0x180ee0c90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateEntries_LambdaJob0_RunWithoutJobSystem_000003A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE0130
		Ram Offset 0x180ee0d30
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateEntries_LambdaJob1_RunWithoutJobSystem_000003B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EE0180
		Ram Offset 0x180ee0d80
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CheckIfDeallocateHudCacheInstance_RunWithoutJobSystem_000003B9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EDFFA0
		Ram Offset 0x180ee0ba0
		Virtual Method Slot: 65535
