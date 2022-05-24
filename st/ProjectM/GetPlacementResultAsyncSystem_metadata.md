Type: ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/<>c__DisplayClass7_0
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/<>c__DisplayClass7_1
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequestNoBurstDueToLog
		ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/ProjectM.CastleBuilding.Placement.<>c__DisplayClass_DoPlacementRequest

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PlacementOperationRequests
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _Results
		Type: System.Collections.Generic.List`1<ProjectM.CastleBuilding.Placement.GetPlacementResultAsyncSystem/Result>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>DoPlacementRequestNoBurstDueToLog_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>DoPlacementRequest_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04868620
		Ram Offset 0x184869220
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04868810
		Ram Offset 0x184869410
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04868820
		Ram Offset 0x184869420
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
		File Offset 0x048684A0
		Ram Offset 0x1848690a0
		Virtual Method Slot: 4

	Method: Initialize$<>c__DisplayClass_DoPlacementRequest_RunWithoutJobSystem_00002751$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04868450
		Ram Offset 0x184869050
		Virtual Method Slot: 65535
