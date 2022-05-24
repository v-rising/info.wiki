Type: ProjectM.CastleBuilding.CastleAreasTeamsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleAreasTeamsSystem/HandledEvent
		ProjectM.CastleBuilding.CastleAreasTeamsSystem/<>c__DisplayClass8_0
		ProjectM.CastleBuilding.CastleAreasTeamsSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: DebugLog
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TeamsFromCastleArea
		Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _JobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: GetTeamsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea, Unity.Entities.Entity>
		File Offset 0x047C26C0
		Ram Offset 0x1847c32c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetTeamsAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea, Unity.Entities.Entity>
		File Offset 0x047C2690
		Ram Offset 0x1847c3290
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047C2840
		Ram Offset 0x1847c3440
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047C28A0
		Ram Offset 0x1847c34a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047C28F0
		Ram Offset 0x1847c34f0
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
		File Offset 0x047C2730
		Ram Offset 0x1847c3330
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047C2AF0
		Ram Offset 0x1847c36f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002668$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C26E0
		Ram Offset 0x1847c32e0
		Virtual Method Slot: 65535
