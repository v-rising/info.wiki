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
		File Offset 0x02A22DC0
		Ram Offset 0x182a23fc0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A22FB0
		Ram Offset 0x182a241b0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A22FF0
		Ram Offset 0x182a241f0
		Virtual Method Slot: 13

	Method: InstantiateFluffs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A226A0
		Ram Offset 0x182a238a0
		Virtual Method Slot: 65535

	Method: InstantiateFluffs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A22AB0
		Ram Offset 0x182a23cb0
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
		File Offset 0x02A233D0
		Ram Offset 0x182a245d0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A22D10
		Ram Offset 0x182a23f10
		Virtual Method Slot: 4
