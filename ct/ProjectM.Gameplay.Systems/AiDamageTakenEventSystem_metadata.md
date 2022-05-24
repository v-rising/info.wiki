Type: ProjectM.AiDamageTakenEventSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AiDamageTakenEventSystem/<>c__DisplayClass4_0
		ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.AiDamageTakenEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Static Field: STORAGE_TIME_SECONDS
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: _EventArchetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026EFC70
		Ram Offset 0x1826f0e70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x026EFD50
		Ram Offset 0x1826f0f50
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x026EF870
		Ram Offset 0x1826f0a70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026F00C0
		Ram Offset 0x1826f12c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x026F0220
		Ram Offset 0x1826f1420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000032$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026EF7D0
		Ram Offset 0x1826f09d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000003B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026EF820
		Ram Offset 0x1826f0a20
		Virtual Method Slot: 65535
