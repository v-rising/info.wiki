Type: OffsetChunkWorldRenderBoundsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetChunkWorldRenderBoundsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Rendering.ChunkWorldRenderBounds chunkComponentData = .GetChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>()
		Unity.Mathematics.float4x4 transformationMatrix = this.TransformationMatrix
		Unity.Mathematics.float4 float4 = this.TransformationMatrix.c1
		Unity.Mathematics.float4 float42 = this.TransformationMatrix.c2
		Unity.Mathematics.float4 float43 = this.TransformationMatrix.c3

		Unity.Mathematics.AABB aABB = Unity.Mathematics.AABB.Transform()

		chunk.SetChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>()
		return


