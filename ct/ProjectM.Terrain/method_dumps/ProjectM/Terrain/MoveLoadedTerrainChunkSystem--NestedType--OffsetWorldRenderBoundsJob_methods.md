Type: OffsetWorldRenderBoundsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetWorldRenderBoundsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Rendering.WorldRenderBounds> nativeArray = .GetNativeArray<Unity.Rendering.WorldRenderBounds>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    Unity.Mathematics.float4x4 transformationMatrix = this.TransformationMatrix
		    Unity.Mathematics.float4 float4 = this.TransformationMatrix.c1
		    Unity.Mathematics.float4 float42 = this.TransformationMatrix.c2
		    Unity.Mathematics.float4 float43 = this.TransformationMatrix.c3

		    Unity.Mathematics.AABB aABB = Unity.Mathematics.AABB.Transform()
		    local7 += 1
		    local8. = constant14

		    System.Int32 count2 = chunk.Count
		endif
        
		return


