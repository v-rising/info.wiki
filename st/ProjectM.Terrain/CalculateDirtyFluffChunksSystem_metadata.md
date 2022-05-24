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
		File Offset 0x018066F0
		Ram Offset 0x1818072f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x018067D0
		Ram Offset 0x1818073d0
		Virtual Method Slot: 9

	Method: GetEventsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk, ProjectM.Terrain.DirtyChunkFluffBounds>
		File Offset 0x018066D0
		Ram Offset 0x1818072d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018064C0
		Ram Offset 0x1818070c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01806820
		Ram Offset 0x181807420
		Virtual Method Slot: 13

	Method: CheckIfSegmentIsDirty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01806500
		Ram Offset 0x181807100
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
