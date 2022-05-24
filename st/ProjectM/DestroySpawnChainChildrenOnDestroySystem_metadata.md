Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>SpawnChain_DestroyChildsOnDestroy_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>SpawnChain_DestroyChildsOnDestroy_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049CA380
		Ram Offset 0x1849caf80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049CA3E0
		Ram Offset 0x1849cafe0
		Virtual Method Slot: 13

	Method: DestroyChildsOnChainDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CA0D0
		Ram Offset 0x1849cacd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <DestroyChildsOnChainDestroy>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CA3F0
		Ram Offset 0x1849caff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnChain
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: activeElement
			Type: ProjectM.SpawnChainData/ActiveChildElement
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049CA1B0
		Ram Offset 0x1849cadb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnChain_DestroyChildsOnDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049CA610
		Ram Offset 0x1849cb210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 