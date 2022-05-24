Type: RotateJob


	Generated Pseudocode:

	Declaring Type: ProjectM.RotateAroundAxisSystem/RotateJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.RotateAroundAxis> nativeArray = .GetNativeArray<ProjectM.RotateAroundAxis>()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> localToWorldType = this.LocalToWorldType

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = .GetNativeArray<Unity.Transforms.LocalToWorld>()
		ulong local11 = 0

		System.Int32 chunkEntityCount = chunk.ChunkEntityCount

		if (chunkEntityCount > 0)
		    chunk. = constant19
		      = chunkEntityCount.
		    chunk. = 
		      = chunkEntityCount.
		    chunk. = constant19
		      = chunkEntityCount.
		    chunk. = 
		      = chunkEntityCount.
		    chunk. = constant19
		      = chunkEntityCount.
		    chunk. = 
		      = chunkEntityCount.
		    chunk. = constant19
		      = chunkEntityCount.
		    chunk. = 

		    if (chunkEntityCount == 0)
		        chunk.m_Chunk = constant20
		          = chunkEntityCount.
		        chunk.m_BatchStartEntityIndex = chunkEntityCount
		          = .
		          = .
		          = .
		          = chunkEntityCount.
		        chunk.m_Chunk = constant22
		          = chunkEntityCount.
		        chunk.m_BatchStartEntityIndex = 
		          = chunkEntityCount.
		        chunk. = constant22
		          = chunkEntityCount.
		        chunk. = 
		          = chunkEntityCount.
		        chunk. = constant22
		          = chunkEntityCount.
		        chunk. = 
		          = chunkEntityCount.
		        chunk. = constant22
		        chunk. = 

		        if (chunkEntityCount != 0)
                    goto INSN_181A2FE61
                endif
		          = chunkEntityCount.
		        chunk.m_Chunk = constant23
		        chunk.m_BatchStartEntityIndex = chunkEntityCount

		        if (chunkEntityCount != 0)
                    goto INSN_181A2FED1
                endif

		        INSN_181A2FED1:

		        if (chunkEntityCount != 0)
                    goto INSN_181A2FEE8
                endif

		        INSN_181A2FEE8:

		        if (chunkEntityCount != 0)
                    goto INSN_181A2FEFE
                endif

		        INSN_181A2FEFE:

		        if (chunkEntityCount != 0)
                    goto INSN_181A2FF14
                endif

		        INSN_181A2FF14:
		        ulong local24 = 0

		        if (local24 == 0)
                    goto INSN_181A30001
                endif

		        if (local24 == 0)
                    goto INSN_181A30001
                endif

		        if (local24 == 0)
                    goto INSN_181A30001
                endif

		        if (local24 == 0)
                    goto INSN_181A30001
                endif

		        Unity.Mathematics.quaternion quaternion = ProjectM.RotateAroundAxisSystem.Rotation(local24) //(LocalToWorld localToWorld)
		        System.Int32 128 = 128
		          = quaternion.
		          = quaternion.
		          = quaternion.
		          = quaternion.
		          = quaternion.
		          = quaternion.
		          = quaternion.

		        if (local24 != 0)
                    goto INSN_181A2FFA2
                endif
		          = quaternion.

		        INSN_181A30001:
		        ulong local28 = 0

		        System.Single single = .Evaluate(local28) //(Single t)

		        if (quaternion == 0)
                    goto INSN_181A3014B
                endif

		        if (quaternion == 1)
                    goto INSN_181A300E4
                endif

		        if (quaternion != 2)
                    goto INSN_181A302C8
                endif

		        Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		        INSN_181A300E4:

		        Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		        INSN_181A3014B:

		        Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.quaternion.AxisAngle()

		        Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()

		        Unity.Mathematics.float3 scale = MathExtensions.GetScale()

		        Unity.Mathematics.float3 position = MathExtensions.GetPosition()

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		        local11 += 1
		         += 1044
		        Unity.Mathematics.float4 float4 = float4x4.c1
		        Unity.Mathematics.float4 float42 = float4x4.c2
		        Unity.Mathematics.float4 float43 = float4x4.c3
		        local12. = constant63
		        local12. = float4
		        local12. = float42
		        local12. = float43

		        System.Int32 chunkEntityCount2 = chunk.ChunkEntityCount

		        INSN_181A302C8:
		    endif
            
		    return


