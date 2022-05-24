Type: ProjectM.TriggerWalkedIntoCompleteRoomSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TriggerWalkedIntoCompleteRoomSystem/<>c__DisplayClass6_0
		ProjectM.TriggerWalkedIntoCompleteRoomSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _CheckedEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _LastQueriedEntityIndex
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04783950
		Ram Offset 0x184784550
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047839F0
		Ram Offset 0x1847845f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04783A30
		Ram Offset 0x184784630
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
		File Offset 0x047836B0
		Ram Offset 0x1847842b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04783DD0
		Ram Offset 0x1847849d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000019CB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04783660
		Ram Offset 0x184784260
		Virtual Method Slot: 65535
