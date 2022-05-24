Type: ProjectM.SetupPrefabSetsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SetupPrefabSetsSystem/<>c__DisplayClass1_0
		ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BCF480
		Ram Offset 0x180bd0080
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BCF610
		Ram Offset 0x180bd0210
		Virtual Method Slot: 13

	Method: TryAdd:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCF7E0
		Ram Offset 0x180bd03e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabSetBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetBuffer>
			Default Value: 
		Parameter 1:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00BCF210
		Ram Offset 0x180bcfe10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00BCF840
		Ram Offset 0x180bd0440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000009C0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCF1C0
		Ram Offset 0x180bcfdc0
		Virtual Method Slot: 65535
