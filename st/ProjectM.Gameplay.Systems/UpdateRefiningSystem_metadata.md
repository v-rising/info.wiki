Type: ProjectM.UpdateRefiningSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateRefiningSystem/ToFinishData
		ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0
		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ToFinish
		Type: Unity.Collections.NativeQueue`1<ProjectM.UpdateRefiningSystem/ToFinishData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>UpdateRefining_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>UpdateRefining_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010C6F40
		Ram Offset 0x1810c7b40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010C6FF0
		Ram Offset 0x1810c7bf0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010C7030
		Ram Offset 0x1810c7c30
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
		File Offset 0x010C6D60
		Ram Offset 0x1810c7960
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010C7820
		Ram Offset 0x1810c8420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateRefining_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010C7A30
		Ram Offset 0x1810c8630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000CF5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010C6CC0
		Ram Offset 0x1810c78c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateRefining_RunWithoutJobSystem_00000CFE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010C6D10
		Ram Offset 0x1810c7910
		Virtual Method Slot: 65535
