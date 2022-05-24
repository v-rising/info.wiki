Type: ProjectM.ShapeshiftSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ShapeshiftSystem/<>c__DisplayClass9_0
		ProjectM.ShapeshiftSystem/ProjectM.<>c__DisplayClass_EnterShapeshiftJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>EnterShapeshiftJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>EnterShapeshiftJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DD3E0
		Ram Offset 0x1848ddfe0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DD580
		Ram Offset 0x1848de180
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
		File Offset 0x048DD200
		Ram Offset 0x1848dde00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForEnterShapeshiftJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x048DDB20
		Ram Offset 0x1848de720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 