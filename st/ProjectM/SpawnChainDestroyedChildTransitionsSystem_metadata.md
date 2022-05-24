Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SpawnChainDestroyedChildTransitionsSystem/<>c__DisplayClass1_0
		ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren

	Field: <>SpawnChain_ListenForDestroyedChildren_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>SpawnChain_ListenForDestroyedChildren_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E3A00
		Ram Offset 0x1847e4600
		Virtual Method Slot: 13

	Method: CreateEventsForDestroyedChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047E3440
		Ram Offset 0x1847e4040
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047E3790
		Ram Offset 0x1847e4390
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnChain_ListenForDestroyedChildren_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047E3A10
		Ram Offset 0x1847e4610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren_RunWithoutJobSystem_00001889$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047E3740
		Ram Offset 0x1847e4340
		Virtual Method Slot: 65535
