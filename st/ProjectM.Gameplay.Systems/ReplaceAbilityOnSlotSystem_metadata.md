Type: ProjectM.ReplaceAbilityOnSlotSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ReplaceAbilityOnSlotSystem/Initialized
		ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0
		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>Spawn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>Spawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>Update_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>Update_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D08250
		Ram Offset 0x180d08e50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D083F0
		Ram Offset 0x180d08ff0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D08480
		Ram Offset 0x180d09080
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00D07EF0
		Ram Offset 0x180d08af0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D08CF0
		Ram Offset 0x180d098f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdate_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D08F60
		Ram Offset 0x180d09b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_00000496$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D07E50
		Ram Offset 0x180d08a50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Update_RunWithoutJobSystem_0000049F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D07EA0
		Ram Offset 0x180d08aa0
		Virtual Method Slot: 65535
