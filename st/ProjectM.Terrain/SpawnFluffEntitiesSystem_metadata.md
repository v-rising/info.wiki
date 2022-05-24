Type: ProjectM.Terrain.SpawnFluffEntitiesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.SpawnFluffEntitiesSystem/FluffInstanceBuffer
		ProjectM.Terrain.SpawnFluffEntitiesSystem/BatchedFluffsToSetup
		ProjectM.Terrain.SpawnFluffEntitiesSystem/SetupBatchedFluffInstancesJob

	Field: _FluffSegmentQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NonInitializedFluffSegmentQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _BatchesToSetup
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.SpawnFluffEntitiesSystem/BatchedFluffsToSetup>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SingletonEntityQuery_WorldTypeSingleton_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01111920
		Ram Offset 0x181112520
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01111B10
		Ram Offset 0x181112710
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01111B50
		Ram Offset 0x181112750
		Virtual Method Slot: 13

	Method: InstantiateFluffs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01111200
		Ram Offset 0x181111e00
		Virtual Method Slot: 65535

	Method: InstantiateFluffs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01111610
		Ram Offset 0x181112210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: isChunkEditor
			Type: System.Boolean
			Default Value: 
	Method: SpawnFluff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01111F30
		Ram Offset 0x181112b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: segmentGroupEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: segmentGroup
			Type: ProjectM.Terrain.ChunkFluffSegmentPrefab
			Default Value: 
		Parameter 2:
			Name: isChunkEditor
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: fluffCount
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01111870
		Ram Offset 0x181112470
		Virtual Method Slot: 4
