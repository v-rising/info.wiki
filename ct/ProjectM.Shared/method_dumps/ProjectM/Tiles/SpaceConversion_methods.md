Type: SpaceConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 WorldTileToIndex(Unity.Mathematics.int2 pos)
		System.Int64 local1 = pos * 0x3200
		local1 += pos
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 WorldTileToIndex(System.Int32 x, System.Int32 y)
		System.Int64 local2 = x * 0x3200
		local2 += x
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 WorldToIndex(System.Single x, System.Single y)

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor(null) //(float2 x)
		System.Int64 local5 = local4 * 0x3200
		local5 += 
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 WorldToIndex(Unity.Mathematics.float2 pos)

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor(pos) //(float2 x)
		System.Int64 local4 = pos * 0x3200
		local4 += pos
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 ChunkTileToIndex(Unity.Mathematics.int2 pos)
		pos += pos
		return pos



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 ChunkTileToIndex(System.Int32 x, System.Int32 y)
		x += x
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 WorldIndexToTile(System.Int32 index)
		System.UInt64 local2 = (System.UInt64) index / 12800
		local2 += local2
		System.Int64 local3 = local2 * 0x3200
		index -= local3
		return index



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 WorldIndexToWorld(System.Int32 index)
		System.UInt64 local3 = (System.UInt64) index / 12800
		local3 += local3
		System.Int64 local4 = local3 * 0x3200
		index -= local4
		System.Single local5 =  * 0.5
		System.Single local6 =  * 0.5
		return index



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 ChunkIndexToTile(System.Int32 index)
		System.UInt64 local2 = (System.UInt64) index / 320
		local2 += local2
		index -= local2
		return index



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 WorldToTile(System.Single x, System.Single y)

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor(null) //(float2 x)
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 WorldToTile(Unity.Mathematics.float2 pos)

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor(pos) //(float2 x)
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 WorldToTile(System.Single value)
		return Math



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 WorldToPivotedTile(System.Single x, System.Single y, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.TilePivot.ToSnappedTile()
		return int2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 WorldToPivotedTile(Unity.Mathematics.float2 pos, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.TilePivot.ToSnappedTile()
		return int2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 WorldToTileUnsnapped(Unity.Mathematics.float2 pos)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Single WorldToTileUnsnapped(System.Single value)
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 LocalToTile(System.Single x, System.Single y)

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor(null) //(float2 x)
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 LocalToTile(Unity.Mathematics.float2 pos)
		System.Single local2 = pos * 2
		System.Single local3 =  * 2

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.floor(pos) //(float2 x)
		return float2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Int32 LocalToTile(System.Single value)
		return Math



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 LocalToPivotedTile(System.Single x, System.Single y, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.TilePivot.ToSnappedTile()
		return int2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.int2 LocalToPivotedTile(Unity.Mathematics.float2 pos, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y
		System.Single local5 = pos * 2
		System.Single local6 =  * 2

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.TilePivot.ToSnappedTile()
		return int2



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 LocalToTileUnsnapped(Unity.Mathematics.float2 pos)
		System.Single local1 = pos * 2
		System.Single local2 =  * 2
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Single LocalToTileUnsnapped(System.Single value)
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 TileToWorld(System.Int32 x, System.Int32 y)
		System.Single local2 =  * 0.5
		System.Single local3 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 TileToWorld(Unity.Mathematics.int2 tile)
		System.Single local1 =  * 0.5
		System.Single local2 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 TileToWorld(Unity.Mathematics.float2 tile)
		System.Single local1 = tile * 0.5
		System.Single local2 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Single TileToWorld(System.Int32 value)
		System.Single local1 =  * 0.5
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Single TileToWorld(System.Single value)
		System.Single local1 = value * 0.5
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 PivotedTileToWorld(System.Int32 x, System.Int32 y, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		x += 4294960896
		. = 0
		System.Single single = pivotSettings.CustomPivotPoint.y
		System.Single local6 =  * 0.5
		System.Single local7 =  * 0.5

		Unity.Mathematics.float2 pivotOffset = ProjectM.Tiles.TilePivot.GetPivotOffset()
		return pivotOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 PivotedTileToWorld(Unity.Mathematics.int2 tile, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y
		System.Single local6 =  * 0.5
		System.Single local7 =  * 0.5

		Unity.Mathematics.float2 pivotOffset = ProjectM.Tiles.TilePivot.GetPivotOffset()
		return pivotOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 TileToLocal(System.Int32 x, System.Int32 y)
		System.Single local2 =  * 0.5
		System.Single local3 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 TileToLocal(Unity.Mathematics.int2 tile)
		System.Single local1 =  * 0.5
		System.Single local2 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 TileToLocal(Unity.Mathematics.float2 tile)
		System.Single local1 = tile * 0.5
		System.Single local2 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Single TileToLocal(System.Int32 value)
		System.Single local1 =  * 0.5
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static System.Single TileToLocal(System.Single value)
		System.Single local1 = value * 0.5
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 PivotedTileToLocal(System.Int32 x, System.Int32 y, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y
		System.Single local6 =  * 0.5
		System.Single local7 =  * 0.5

		Unity.Mathematics.float2 pivotOffset = ProjectM.Tiles.TilePivot.GetPivotOffset()
		return pivotOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 PivotedTileToLocal(Unity.Mathematics.int2 tile, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y
		System.Single local5 =  * 0.5
		System.Single local6 =  * 0.5

		Unity.Mathematics.float2 pivotOffset = ProjectM.Tiles.TilePivot.GetPivotOffset()
		return pivotOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SpaceConversion
	static Unity.Mathematics.float2 PivotedTileToLocal(Unity.Mathematics.float2 tile, ProjectM.TilePivotSettings pivotSettings, ProjectM.Tiles.TileRotation tileRotation)
		System.Single single = pivotSettings.CustomPivotPoint.y
		System.Single local5 =  * 0.5
		System.Single local6 = tile * 0.5

		Unity.Mathematics.float2 pivotOffset = ProjectM.Tiles.TilePivot.GetPivotOffset()
		return pivotOffset


