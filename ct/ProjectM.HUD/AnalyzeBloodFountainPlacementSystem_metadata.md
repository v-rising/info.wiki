Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c__DisplayClass9_0
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis
		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0

	Static Field: MAX_CHECKS_PER_FRAME
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: BLOCK_RADIUS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: BLOCK_DIAMETER
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PreviewPlacementQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>UpdateBloodfountainPlacementAnalysis_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>DrawDebug_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>DrawDebug_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255D560
		Ram Offset 0x18255e760
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255D720
		Ram Offset 0x18255e920
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0255D730
		Ram Offset 0x18255e930
		Virtual Method Slot: 13

	Method: DrawDebug:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255CD20
		Ram Offset 0x18255df20
		Virtual Method Slot: 65535

	Method: TryFindNextToCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0255DB00
		Ram Offset 0x18255ed00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>
			Default Value: 
		Parameter 1:
			Name: nextBlockToCheck
			Type: System.Int32
			Default Value: 
	Method: TryQueueBlockForAnalyze:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255DC20
		Ram Offset 0x18255ee20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>
			Default Value: 
		Parameter 1:
			Name: blockPos
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: BlockToBufferIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0255CCC0
		Ram Offset 0x18255dec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockX
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: blockY
			Type: System.Int32
			Default Value: 
	Method: BufferIndexToBlock:
		Accessibility: Private
		Return Type: Unity.Mathematics.int2
		File Offset 0x0255CCF0
		Ram Offset 0x18255def0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: UpdateOperation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0255E2B0
		Ram Offset 0x18255f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fountainWorldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: analyzeOperation
			Type: ProjectM.UI.AnalyzeBloodFountainPlacement
			Default Value: 
		Parameter 2:
			Name: blockBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>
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
		File Offset 0x0255CF00
		Ram Offset 0x18255e100
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0255DF20
		Ram Offset 0x18255f120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateBloodfountainPlacementAnalysis_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0255E0E0
		Ram Offset 0x18255f2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDrawDebug_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0255DD50
		Ram Offset 0x18255ef50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DrawDebug_LambdaJob0_RunWithoutJobSystem_00000315$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0255CEB0
		Ram Offset 0x18255e0b0
		Virtual Method Slot: 65535
