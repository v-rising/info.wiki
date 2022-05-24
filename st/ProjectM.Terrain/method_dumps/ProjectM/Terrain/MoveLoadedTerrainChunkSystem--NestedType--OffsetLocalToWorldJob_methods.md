Type: OffsetLocalToWorldJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetLocalToWorldJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray = .GetNativeArray<Unity.Transforms.LocalToWorld>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .
		      = .
		      = .
		    Unity.Mathematics.float4x4 transformationMatrix = this.TransformationMatrix
		    Unity.Mathematics.float4 float4 = this.TransformationMatrix.c1
		    Unity.Mathematics.float4 float42 = this.TransformationMatrix.c2
		    Unity.Mathematics.float4 float43 = this.TransformationMatrix.c3

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		    local7 += 1
		    Unity.Mathematics.float4 float44 = float4x4.c1
		    Unity.Mathematics.float4 float45 = float4x4.c2
		    Unity.Mathematics.float4 float46 = float4x4.c3
		    local8. = constant14
		    local8. = float44
		    local8. = float45
		    local8. = float46

		    System.Int32 count2 = chunk.Count
		endif
        
		return


