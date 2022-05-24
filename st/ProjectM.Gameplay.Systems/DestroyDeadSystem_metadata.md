Type: ProjectM.Gameplay.Systems.DestroyDeadSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.DestroyDeadSystem/<>c__DisplayClass4_0
		ProjectM.Gameplay.Systems.DestroyDeadSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EntitiesToDestroy
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0148D230
		Ram Offset 0x18148de30
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0148D2C0
		Ram Offset 0x18148dec0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0148D300
		Ram Offset 0x18148df00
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
		File Offset 0x0148D000
		Ram Offset 0x18148dc00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0148D580
		Ram Offset 0x18148e180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000116A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0148CFB0
		Ram Offset 0x18148dbb0
		Virtual Method Slot: 65535
