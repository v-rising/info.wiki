Type: CheckOnScreenJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CheckOnScreenSystem/CheckOnScreenJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.CheckOnScreen> nativeArray = .GetNativeArray<ProjectM.CheckOnScreen>()

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()

		System.Boolean boolean = chunk.Has<ProjectM.Hideable>()

		Unity.Collections.NativeArray`1<ProjectM.Hideable> nativeArray3 = chunk.GetNativeArray<ProjectM.Hideable>()
		ulong local12 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local14 = 0

		    System.Boolean boolean2 = chunk.Has<ProjectM.Hideable>()
		      = boolean2.

		    System.Boolean isOnScreen = .IsOnScreen()
		    ulong local19 = 0

		    if (isOnScreen != False)
		    endif
            

		    if (local19 == 0)
                goto INSN_1821EEE33
            endif
		    System.Boolean local22 = isOnScreen == False

		    if (isOnScreen == False)
                goto INSN_1821EEE33
            endif

		    INSN_1821EEE33:
		    local12 += 1
		     += 12
		     += 1
		     += 20

		    System.Int32 count2 = chunk.Count
		endif
        
		return


