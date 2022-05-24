Type: Instance


	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1/Instance
	Unity.Collections.NativeList`1<ProjectM.DrawTileGridJob`1/TerrainChunkIntersection<TShowGridComponent>> GetTerrainChunkIntersections(ProjectM.Terrain.TerrainChunkLookup terrainChunks, UnityEngine.Color outOfBoundsColor, Unity.Collections.Allocator allocator)
		ulong local4 = 0

		if ( == 1)
		endif
        

		..ctor()
		ulong local6 = 0
		System.Int32 9 = 9

		.LogIfUnreasonable(9, local6) //(BoundsCheckSource source, Int32 guidHash)
		  = terrainChunks.
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()
		ulong local9 = 0

		if (intersectingChunks <= 0)
            goto INSN_1804C575A
        endif

		[instruction error - managed method being called is null]

		Unity.Mathematics.int2 size = .GetSize()

		System.Boolean boolean = .TryGetCoreChunk()

		if (boolean != False)
            goto INSN_1804C578F
        endif

		if (local4 >= local4)
            goto INSN_1804C5739
        endif

		if (local4 >= local4)
            goto INSN_1804C5728
        endif
		  = terrainChunks.
		local4 -= local4
		local4 -= local4
		size += local4

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(local4) //(Color c)
		  = terrainChunks.
		local4 += 1
		System.Int32 local19 = size.x
		local4.m_value = color32

		INSN_1804C5728:
		local4 += 1

		INSN_1804C5739:
		local9 += 1
		local4 += 24

		INSN_1804C575A:
		throw new System.MissingMethodException()
		size.x = constant15
		return size

		INSN_1804C578F:

		ProjectM.BoundsMinMax boundsMinMax = local4.Offset(local4) //(int2 tileOffset)
		  = local4.
		  = .

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1/Instance
	System.Int32 GetTextureIndex(System.Int32 x, System.Int32 y)
		System.Int32 drawSize = this.DrawSize
		System.Int32 local4 = drawSize * y
		local4 += x
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1/Instance
	Unity.Mathematics.int2 GetWorldXY(System.Int32 x, System.Int32 y)
		ProjectM.BoundsMinMax worldBounds = this.WorldBounds
		worldBounds += x
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1/Instance
	System.Boolean TryGetTextureIndexFromWorldTile(Unity.Mathematics.int2 worldTile, System.Int32& textureIndex)

		System.Boolean boolean = .Contains(worldTile) //(int2 tile)

		if (boolean != False)
		    ProjectM.BoundsMinMax worldBounds = this.WorldBounds
		    System.Int32 local6 = worldTile.x
		    local6 -= worldBounds
		    worldTile -= worldBounds
		    System.Int32 drawSize = this.DrawSize

		    if (local6 < drawSize)

		        if (local6 < drawSize)

		            System.Int32 localIndexFromLocalTile = .GetLocalIndexFromLocalTile()
		            textureIndex.m_value = localIndexFromLocalTile
		        else
		            ulong local12 = 0
		        endif
                
		        return local12


