Type: TerrainChunkShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Int32 get_X()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Int32 get_Y()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Void .ctor(Unity.Mathematics.int2 chunkCoordinate)
		this.Chunk = chunkCoordinate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Void .ctor(System.Int32 x, System.Int32 y)
		this.Chunk = x
		this. = y
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	Unity.Mathematics.int2 GetTileOffset()
		  = this.
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	Unity.Mathematics.int2 GetBlockOffset()
		  = this.
		il2cppMethodInfo += il2cppMethodInfo
		this += this
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	Unity.Mathematics.float2 GetWorldOffset()
		System.Single local1 =  * 160
		System.Single local2 =  * 160
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Int32 GetHashCode()
		System.Int64 local1 = constant1 * 0x83B58237
		System.UInt64 local7 = local5 * local2
		local1 += 2849577407
		local1 += local1
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)
		            System.Boolean local4 =  == local3
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Boolean Equals(Unity.Mathematics.int2 other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 =  == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.Boolean Equals(ProjectM.Terrain.TerrainChunkShared other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 =  == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	static ProjectM.Terrain.TerrainChunkShared FromPosition(Unity.Mathematics.float3 worldPos)
		System.Single single = worldPos.z

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		return terrainChunk



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	Unity.Mathematics.int2 GetRelativeTileCoordinate(Unity.Mathematics.float3 worldPos)
		System.Single single = worldPos.z
		ulong local3 = 0

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		  = this.
		System.Int32 local6 = int2.x
		local6 -= il2cppMethodInfo
		int2 -= il2cppMethodInfo
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	static Unity.Mathematics.int2 GetLocalTileCoordinate(Unity.Mathematics.float3 worldPos)
		System.Single single = worldPos.z

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		ulong local4 = 0
		System.Single single2 = worldPos.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		System.Int32 local8 = int2.x
		local8 -= 
		int2 -= local7
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	ProjectM.BoundsMinMax GetBounds()
		this += local1
		this.Chunk = this
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	Unity.Mathematics.float4x4 GetWorldTransformMatrix(ProjectM.Terrain.OrthogonalRotation rotation, System.Boolean includeWorldOffset)

		if (il2cppMethodInfo != 0)
		    System.Single local3 =  * 160
		    System.Single local4 =  * 160
		else
		endif
        

		Unity.Mathematics.float4x4 worldTransformMatrix = ProjectM.Terrain.TerrainChunk.GetWorldTransformMatrix()
		Unity.Mathematics.float4 float4 = worldTransformMatrix.c1
		this.Chunk = constant3
		Unity.Mathematics.float4 float42 = worldTransformMatrix.c2
		this. = float4
		Unity.Mathematics.float4 float43 = worldTransformMatrix.c3
		this. = float42
		this. = float43
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkShared
	System.String ToString()
		  = this.

		System.String string = System.String.Format()
		return string


