Type: CreateComponentCommandsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/CreateComponentCommandsJob
	System.Void Execute(System.Int32 jobIndex)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 32 = 32
		System.Int32 2 = 2

		..ctor(32, 2) //(Int32 initialCapacity, Allocator allocator)
		System.Int32 32 = 32
		System.Int32 2 = 2

		..ctor(32, 2) //(Int32 initialCapacity, Allocator allocator)
		  = this.
		System.Int32 12 = 12

		ProjectM.Network.ScheduleUtility.CalculateStartIndexAndCount()

		if (local4 < local4)
		      = local4.
		      = local4.

		    System.Boolean boolean = .TryGetSharedComponent()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        if (boolean != False)

		            ProjectM.Network.UpdateSnapshotsSystem.GetComponentsForNetworkArchetype(local4, local3) //(NetworkSnapshotType networkArchetype, NativeList`1 networkedComponents)
		        endif
                

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean == False)
                    goto INSN_1803BFC9D
                endif

		        ProjectM.Network.UpdateSnapshotsSystem.GetNetworkedComponentsForArchetype()

		        [instruction error - managed method being called is null]

		        INSN_1803BFC9D:
		        System.UInt32 lastSystemVersion = this.LastSystemVersion

		        System.Boolean boolean2 = .DidOrderChange(lastSystemVersion) //(UInt32 version)

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_1803BFE01
                endif

		        T current = .Current
		          = .

		        if (boolean2 != False)
                    goto INSN_1803BFD6B
                endif

		        System.Boolean boolean4 = UnsafeChunkUtility.DidChangeWithTypeIndexInArchetype()

		        if (boolean4 == False)
                    goto INSN_1803BFCF0
                endif

		        INSN_1803BFD6B:

		        .Enqueue(local4) //(T value)

		        INSN_1803BFE01:
		        local4 += 1

		        .Dispose()

		        if (local4 != 0)
                    goto INSN_1803BFFDF
                endif

		        if (local4 == 0)
                    goto INSN_1803BFE81
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1803BFE81:
		        local4 += 1
		    endif
            

		    UnityEngine.Debug.LogError("Failed to fetch NetworkArchetype from chunk that had NetworkId! What is this chunk? Dumping all component types below!") //(Object message)

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		    if (local4 <= 0)
                goto INSN_1803BFFCC
            endif

		    System.String string = System.String.Format("ComponentType {0}: {1} (TypeIndex: {2})", local36, local36, local36) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local4 += 1
		endif
        
		return

		INSN_1803BFFDF:


