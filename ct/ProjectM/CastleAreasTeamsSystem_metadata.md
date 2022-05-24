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
		File Offset 0x01DFEE50
		Ram Offset 0x181e00050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetTeamsAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea, Unity.Entities.Entity>
		File Offset 0x01DFEE20
		Ram Offset 0x181e00020
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DFEFD0
		Ram Offset 0x181e001d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DFF030
		Ram Offset 0x181e00230
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DFF080
		Ram Offset 0x181e00280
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
		File Offset 0x01DFEEC0
		Ram Offset 0x181e000c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01DFF280
		Ram Offset 0x181e00480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002668$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFEE70
		Ram Offset 0x181e00070
		Virtual Method Slot: 65535
