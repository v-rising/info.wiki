Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.CalculateDirtyFluffChunksSystem/CalculateDirtyFluffChunksJob

	Field: _HashMapJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DirtyEventsByChunk
		Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.DirtyChunkFluffBounds>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DirtyTileBoundsManager
		Type: ProjectM.DirtyTileBoundsManager
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InputHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032D5580
		Ram Offset 0x1832d6780
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032D5660
		Ram Offset 0x1832d6860
		Virtual Method Slot: 9

	Method: GetEventsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk, ProjectM.Terrain.DirtyChunkFluffBounds>
		File Offset 0x032D5560
		Ram Offset 0x1832d6760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02475C20
		Ram Offset 0x182476e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032D56B0
		Ram Offset 0x1832d68b0
		Virtual Method Slot: 13

	Method: CheckIfSegmentIsDirty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D5390
		Ram Offset 0x1832d6590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupedDirtyEvents
			Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk, ProjectM.Terrain.DirtyChunkFluffBounds>
			Default Value: 
		Parameter 1:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: boundsToCheck
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: dirtyBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
