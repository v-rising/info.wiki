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
		File Offset 0x00EC59A0
		Ram Offset 0x180ec65a0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EC5A80
		Ram Offset 0x180ec6680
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
		File Offset 0x00EC55A0
		Ram Offset 0x180ec61a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EC5DF0
		Ram Offset 0x180ec69f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EC5F50
		Ram Offset 0x180ec6b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000032$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EC5500
		Ram Offset 0x180ec6100
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000003B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EC5550
		Ram Offset 0x180ec6150
		Virtual Method Slot: 65535
