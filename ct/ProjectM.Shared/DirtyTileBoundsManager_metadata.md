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
		File Offset 0x03B65270
		Ram Offset 0x183b66470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boundsOutputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386AE80
		Ram Offset 0x18386c080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetMergedDirtyTileBoundsAndComplete:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.BoundsMinMax>
		File Offset 0x03B65290
		Ram Offset 0x183b66490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.DirtyTileBoundsType
			Default Value: 
	Method: GetMergedDirtyTileBoundsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.BoundsMinMax>
		File Offset 0x03B65320
		Ram Offset 0x183b66520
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
		File Offset 0x03B655C0
		Ram Offset 0x183b667c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B65A10
		Ram Offset 0x183b66c10
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B65B30
		Ram Offset 0x183b66d30
		Virtual Method Slot: 13

	Method: HandleDoubleEditorFluffDirtying:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B653A0
		Ram Offset 0x183b665a0
		Virtual Method Slot: 65535

	Method: ScheduleMergeDirtyBoundsJobs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B66080
		Ram Offset 0x183b67280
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
