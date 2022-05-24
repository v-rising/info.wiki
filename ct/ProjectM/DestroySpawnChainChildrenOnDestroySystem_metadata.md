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
		File Offset 0x0242A200
		Ram Offset 0x18242b400
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0242A260
		Ram Offset 0x18242b460
		Virtual Method Slot: 13

	Method: DestroyChildsOnChainDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02429F50
		Ram Offset 0x18242b150
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <DestroyChildsOnChainDestroy>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0242A270
		Ram Offset 0x18242b470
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
		File Offset 0x0242A030
		Ram Offset 0x18242b230
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSpawnChain_DestroyChildsOnDestroy_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0242A490
		Ram Offset 0x18242b690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 