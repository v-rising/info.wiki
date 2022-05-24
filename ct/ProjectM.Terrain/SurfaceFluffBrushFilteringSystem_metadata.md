Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentId
		ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentBrushData
		ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FindSegments
		ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FilterSegmentByBrush
		ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SetBrushSegmentsEnabledJob

	Field: _SurfaceFluffParentsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SurfaceFluffSubGroupsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CalculateDirtyFluffSystem
		Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _RenderFluffBarrier
		Type: ProjectM.Terrain.RenderFluffBarrier
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _AddedSegmentIds
		Type: Unity.Collections.NativeHashSet`1<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentId>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SegmentIdsToCheck
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentId>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SegmentBrushDatas
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SegmentBrushData>
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A26390
		Ram Offset 0x182a27590
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A26630
		Ram Offset 0x182a27830
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A266B0
		Ram Offset 0x182a278b0
		Virtual Method Slot: 13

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
