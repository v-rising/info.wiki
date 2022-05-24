Type: ProjectM.Terrain.SurfaceFluffAllowanceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.SurfaceFluffAllowanceSystem/BakedDataAccessors
		ProjectM.Terrain.SurfaceFluffAllowanceSystem/UpdateSurfaceFluffAllowance

	Field: _TerrainChunksQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SurfaceFluffTileModelDataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CalculateDirtyFluffSystem
		Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A25BF0
		Ram Offset 0x182a26df0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A25E40
		Ram Offset 0x182a27040
		Virtual Method Slot: 13

	Method: WriteSurfaceFluffAllowance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A26210
		Ram Offset 0x182a27410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: surfaceFluffTiles
			Type: ProjectM.Tiles.TileDatas`1<ProjectM.SurfaceFluffData>
			Default Value: 
		Parameter 2:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: chunkTileOffset
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 4:
			Name: fluffAllowance
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance>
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
