Type: CreateChunkCommandsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/CreateChunkCommandsJob
	System.Void Execute()

		.Clear()

		.Clear()

		System.Int32 count = .Count

		if (count != 0)

		    System.Int32 count2 = .Count

		    if (count2 > 0)

		        T t = .Dequeue()
		          = .

		        .Add()

		        System.Int32 count3 = .Count
		    endif
            
		    ulong local6 = 0

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		    if ( <= 0)
                goto INSN_1803BF952
            endif

		    ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand>()
		    System.Int32 1 = 1
		    System.Int64 local9 = 1

		    if (1 >= )
                goto INSN_1803BF8F4
            endif

		    ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand>()

		    if (constant37 != constant41)
                goto INSN_1803BF8F4
            endif
		    local9 += 1
		     += 1

		    INSN_1803BF8F4:
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    .Add()
		    local6 += local9

		    INSN_1803BF952:
		endif
        
		return


