Type: SetupNetworkIds


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIds
	static System.Void GrowIdGenerations(Unity.Collections.NativeList`1<System.Byte> idGenerations, Unity.Collections.NativeQueue`1<System.Int32> freeIds, System.Int32 maxNetworkIndex)

		System.Int32 length = idGenerations.Length

		System.Int32 length2 = idGenerations.Length
		length2 += length2

		if (length2 > maxNetworkIndex)

		    idGenerations.ResizeUninitialized(length2) //(Int32 length)

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		    if (length >= idGenerations)
                goto INSN_182136D37
            endif
		    Unity.Collections.LowLevel.Unsafe.UnsafeList* local7 = idGenerations.m_ListData
		    maxNetworkIndex = length
		    System.Int64 local8 = 1
		    local7 -= length

		    if (length >= idGenerations)
                goto INSN_182136D37
            endif

		    freeIds.Enqueue(length) //(T value)
		    length += 1

		    INSN_182136D37:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIds
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray2 = .GetNativeArray<ProjectM.Network.NetworkId>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    count -= 
		    ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		    System.Boolean boolean = .Equals(empty) //(NetworkId other)

		    if (boolean != False)

		        System.Int32 count2 = .Count

		        if (count2 == 0)

		            System.Int32 length = .Length

		            System.Int32 length2 = .Length
		            System.Int32 local21 = length2 + 1

		            ProjectM.Network.SetupNetworkIds.GrowIdGenerations()
		            length = length2

		            System.Int32 length3 = .Length
		            local21 = length3

		            System.String string = System.String.Format("Ran out of networked ids. Resizing IdGenerations from {0} to {1}", length, local21) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogWarning(string) //(Object message)
		        endif
                

		        System.Int32 int32 = .Dequeue()

		        System.Byte item = .Item

		        if (int32 <= 0xFFFFE)
                    goto INSN_182136B3E
                endif

		        System.String string2 = System.String.Format("When setting up networkIds, a NetworkId was outside the valid values: {0}:{1}", item, item) //(String format, Object arg0, Object arg1)
		        ulong local30 = 0

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        INSN_182136B3E:

		        System.Boolean boolean2 = this.TryAdd(local30, chunk) //(TKey key, TValue item)

		        if (boolean2 != False)
                    goto INSN_182136BCF
                endif

		        System.String string3 = System.String.Format("Failed to add networkId: {0}:{1} to the networkIdMap since it already existed.", local32, local33) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string3) //(Object message)
		    endif
            
		    local10 += 1
		     += 8

		    System.Int32 count3 = .Count
		endif
        
		return


