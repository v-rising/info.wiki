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
		File Offset 0x01F93C90
		Ram Offset 0x181f94e90
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F93E80
		Ram Offset 0x181f95080
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F93E90
		Ram Offset 0x181f95090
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
		File Offset 0x01F93B10
		Ram Offset 0x181f94d10
		Virtual Method Slot: 4

	Method: Initialize$<>c__DisplayClass_DoPlacementRequest_RunWithoutJobSystem_00002751$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F93AC0
		Ram Offset 0x181f94cc0
		Virtual Method Slot: 65535
