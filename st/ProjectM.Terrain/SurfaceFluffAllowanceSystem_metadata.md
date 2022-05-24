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
		File Offset 0x01114750
		Ram Offset 0x181115350
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011149A0
		Ram Offset 0x1811155a0
		Virtual Method Slot: 13

	Method: WriteSurfaceFluffAllowance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01114D70
		Ram Offset 0x181115970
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
