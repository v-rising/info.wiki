Type: ProjectM.GatherAggroCandidatesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.GatherAggroCandidatesSystem/GatherAggroCandidatesJob
		ProjectM.GatherAggroCandidatesSystem/<>c
		ProjectM.GatherAggroCandidatesSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _CollisionDetectionSystem
		Type: ProjectM.CollisionDetectionSystem_Server
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _FactionLookupSystem
		Type: ProjectM.FactionLookupSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ServerGameBalanceSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01046C20
		Ram Offset 0x181047820
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01046FB0
		Ram Offset 0x181047bb0
		Virtual Method Slot: 13

	Method: GetTimeOfDay:
		Accessibility: Private
		Return Type: ProjectM.TimeOfDay
		File Offset 0x010467C0
		Ram Offset 0x1810473c0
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
		File Offset 0x01046910
		Ram Offset 0x181047510
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010479D0
		Ram Offset 0x1810485d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000145$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010468C0
		Ram Offset 0x1810474c0
		Virtual Method Slot: 65535
