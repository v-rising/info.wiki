Type: EnableEntitiesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/EnableEntitiesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		if (this.SpreadOutWork != False)

		    System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		    if (boolean == False)
                goto INSN_181C2B08D
            endif
		endif
        
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .GetNativeArray<Unity.Transforms.Translation>()

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .GetNativeArray()

		if (nativeArray2 <= 0)
            goto INSN_181C2B08D
        endif
		System.Void* local13 = nativeArray2.m_Buffer
		  = .
		 += nativeArray2

		[instruction error - managed method being called is null]

		if ( >= nativeArray2)
            goto INSN_181C2B071
        endif

		[instruction error - managed method being called is null]

		if (nativeArray2 == 0)
            goto INSN_181C2B071
        endif

		.Enqueue()

		INSN_181C2B071:

		if (nativeArray2 != 0)
            goto INSN_181C2AFF0
        endif

		INSN_181C2B08D:
		return


