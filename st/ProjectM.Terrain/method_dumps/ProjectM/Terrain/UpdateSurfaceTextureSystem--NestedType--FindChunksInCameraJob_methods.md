Type: FindChunksInCameraJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateSurfaceTextureSystem/FindChunksInCameraJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunk> terrainChunkType = this.TerrainChunkType

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk> nativeArray2 = .GetNativeArray<ProjectM.Terrain.TerrainChunk>()

		System.Int32 count = chunk.Count

		if (count > 0)
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float4> cullingPlanes = this.CullingPlanes

		    Unity.Mathematics.AABB aABB = .GetAABB()

		    Unity.Rendering.FrustumPlanes/IntersectResult intersectResult = Unity.Rendering.FrustumPlanes.Intersect()

		    if (intersectResult != 0)

		        .Add()
		    endif
            
		    local4 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return


