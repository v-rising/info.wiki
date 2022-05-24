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
		File Offset 0x022B2C70
		Ram Offset 0x1822b3e70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022B2E00
		Ram Offset 0x1822b4000
		Virtual Method Slot: 13

	Method: TryAdd:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B2FD0
		Ram Offset 0x1822b41d0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x022B2A00
		Ram Offset 0x1822b3c00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022B3030
		Ram Offset 0x1822b4230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000009C0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B29B0
		Ram Offset 0x1822b3bb0
		Virtual Method Slot: 65535
