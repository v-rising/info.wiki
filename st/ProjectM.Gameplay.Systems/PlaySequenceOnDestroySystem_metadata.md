Type: ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/SequenceSpawns
		ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/<>c__DisplayClass5_0
		ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NewSequences
		Type: Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.PlaySequenceOnDestroySystem/SequenceSpawns>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CE21C0
		Ram Offset 0x180ce2dc0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CE2260
		Ram Offset 0x180ce2e60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CE22A0
		Ram Offset 0x180ce2ea0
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
		File Offset 0x00CE1F50
		Ram Offset 0x180ce2b50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CE2550
		Ram Offset 0x180ce3150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000015BF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CE1F00
		Ram Offset 0x180ce2b00
		Virtual Method Slot: 65535
