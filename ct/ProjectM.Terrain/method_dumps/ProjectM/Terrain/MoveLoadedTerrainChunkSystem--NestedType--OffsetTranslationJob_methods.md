Type: OffsetTranslationJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetTranslationJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .GetNativeArray<Unity.Transforms.Translation>()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> rotationType = this.RotationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Rotation> nativeArray2 = .GetNativeArray<Unity.Transforms.Rotation>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()

		    Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.mul()
		    Unity.Mathematics.float4 float4 = float4x42.c3

		    Unity.Mathematics.float3 col = .GetCol()
		    Unity.Mathematics.float4 float42 = float4x42.c2

		    Unity.Mathematics.float3 col2 = .GetCol()
		    Unity.Mathematics.float4 float43 = float4x42.c1

		    Unity.Mathematics.float3 col3 = .GetCol()

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		    local9 += 1
		     += 12
		    local10. = constant40

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetTranslationJob
	Unity.Mathematics.float3 GetCol(Unity.Mathematics.float4 col)
		this.TranslationType = constant1
		this. = 
		this. = 
		return this


