Type: ProjectM.Sequencer.BuffSequenceSystem_Spawn:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.BuffSequenceSystem_Spawn/<>c__DisplayClass8_0
		ProjectM.Sequencer.BuffSequenceSystem_Spawn/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionSytem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047BE070
		Ram Offset 0x1847bec70
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047BE1E0
		Ram Offset 0x1847bede0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047BE260
		Ram Offset 0x1847bee60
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
		File Offset 0x047BDE00
		Ram Offset 0x1847bea00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047BE780
		Ram Offset 0x1847bf380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001C41$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047BDDB0
		Ram Offset 0x1847be9b0
		Virtual Method Slot: 65535
