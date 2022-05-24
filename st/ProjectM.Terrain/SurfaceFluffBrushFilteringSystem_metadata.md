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
		File Offset 0x01114EF0
		Ram Offset 0x181115af0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01115190
		Ram Offset 0x181115d90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01115210
		Ram Offset 0x181115e10
		Virtual Method Slot: 13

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
