Type: ProjectM.UnlockProgressionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CurveCollectionSystem
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _EntitiesToUpdateProgressionBufferFor
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>CheckProgression_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>CheckProgression_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>PurchaseProgression_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>PurchaseProgression_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0478BDF0
		Ram Offset 0x18478c9f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0478BF60
		Ram Offset 0x18478cb60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0478BFA0
		Ram Offset 0x18478cba0
		Virtual Method Slot: 13

	Method: FetchProgressionPointsCost:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0478B4A0
		Ram Offset 0x18478c0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progressionTree
			Type: ProjectM.UI.ProgressionTree
			Default Value: 
		Parameter 1:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: cost
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: levelRequirement
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: requirement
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
		File Offset 0x0478B920
		Ram Offset 0x18478c520
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCheckProgression_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0478C5E0
		Ram Offset 0x18478d1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPurchaseProgression_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0478C770
		Ram Offset 0x18478d370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000F8A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0478B8D0
		Ram Offset 0x18478c4d0
		Virtual Method Slot: 65535
