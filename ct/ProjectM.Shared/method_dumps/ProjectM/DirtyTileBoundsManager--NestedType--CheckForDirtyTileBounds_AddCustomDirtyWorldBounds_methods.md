Type: CheckForDirtyTileBounds_AddCustomDirtyWorldBounds


	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_AddCustomDirtyWorldBounds
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.CustomDirtyTileBoundsEvent> nativeArray2 = .GetNativeArray<ProjectM.CustomDirtyTileBoundsEvent>()

		System.Boolean boolean = chunk.Has<ProjectM.PrefabGUID>()

		if (boolean != False)

		    Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> nativeArray3 = chunk.GetNativeArray<ProjectM.PrefabGUID>()
		else
		    ulong local14 = 0
		    System.Int32 1 = 1
		    System.Int32 2 = 2

		    chunk..ctor(local14, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		endif
        
		ulong local17 = 0

		System.Int32 count = chunk.Count

		if (count <= 0)
            goto INSN_181CE7DD6
        endif
		  = this.

		if ( <= 0)
            goto INSN_181CE7D57
        endif

		INSN_181CE7D57:
		ulong local19 = 0
		System.Int32 11 = 11

		chunk.LogIfUnreasonable(11, local19) //(BoundsCheckSource source, Int32 guidHash)

		.Enqueue()

		.DestroyEntity()
		local17 += 1
		 += 4
		 += 8

		System.Int32 count2 = chunk.Count

		INSN_181CE7DD6:
		return


