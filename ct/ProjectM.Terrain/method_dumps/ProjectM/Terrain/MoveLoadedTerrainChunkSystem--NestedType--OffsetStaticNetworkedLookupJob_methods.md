Type: OffsetStaticNetworkedLookupJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticNetworkedLookupJob
	System.Void Execute()
		ulong local1 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local4 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .
		          = .
		          = .
		        Unity.Mathematics.float4x4 transformationMatrix = this.TransformationMatrix

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()

		        .set_Item()
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return


