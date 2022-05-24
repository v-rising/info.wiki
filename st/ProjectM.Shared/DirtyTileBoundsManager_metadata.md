Type: ProjectM.DirtyTileBoundsManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DirtyTileBoundsManager/TileTypeData
		ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_AddCustomDirtyWorldBounds
		ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_MergeDirtyWorldBoundsJob
		ProjectM.DirtyTileBoundsManager/ConvertDirtyBoundsToList

	Static Field: RelevantTileTypes
		Type: ProjectM.TileType
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 61

	Static Field: TileDataCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Field: _DirtyWorldBoundsOutputDeps
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DirtyWorldBoundsQueue
		Type: Unity.Collections.NativeQueue`1<ProjectM.CustomDirtyTileBoundsEvent>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DirtyWorldBoundsList
		Type: Unity.Collections.NativeList`1<ProjectM.CustomDirtyTileBoundsEvent>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ResultDependencies
		Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Datas
		Type: ProjectM.DirtyTileBoundsManager/TileTypeData[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _NewCustomDirtyWorldBoundQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SerializeBarrier
		Type: ProjectM.SerializeBarrier
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _WorldTypeAccessor
		Type: SingletonAccessor`1<ProjectM.WorldTypeSingleton>
		Offset in Defining Type: 0x90
		Has Default: False

	Method: GetDirtyBoundsMergeQueueAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeQueue`1<ProjectM.CustomDirtyTileBoundsEvent>
		File Offset 0x020010E0
		Ram Offset 0x182001ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundsOutputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2FDC0
		Ram Offset 0x181d309c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetMergedDirtyTileBoundsAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.BoundsMinMax>
		File Offset 0x02001100
		Ram Offset 0x182001d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.DirtyTileBoundsType
			Default Value: 
	Method: GetMergedDirtyTileBoundsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.BoundsMinMax>
		File Offset 0x02001190
		Ram Offset 0x182001d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.DirtyTileBoundsType
			Default Value: 
		Parameter 1:
			Name: outputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02001430
		Ram Offset 0x182002030
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02001880
		Ram Offset 0x182002480
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020019A0
		Ram Offset 0x1820025a0
		Virtual Method Slot: 13

	Method: HandleDoubleEditorFluffDirtying:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02001210
		Ram Offset 0x182001e10
		Virtual Method Slot: 65535

	Method: ScheduleMergeDirtyBoundsJobs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02001EF0
		Ram Offset 0x182002af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileTypeData
			Type: ProjectM.DirtyTileBoundsManager/TileTypeData
			Default Value: 
		Parameter 1:
			Name: inputDependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
		Parameter 2:
			Name: resultdependencies
			Type: Unity.Collections.NativeList`1<Unity.Jobs.JobHandle>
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
