Type: SerializeReplaySnapshotChunksJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.SerializeReplaySnapshotChunksJob
	System.Void Execute()
		ulong local2 = 0
		ulong local3 = 0
		Unity.Collections.NativeArray`1<System.Byte> netBufferData = this.NetBufferData
		ulong local6 = 0

		..ctor(netBufferData, local6) //(NativeArray`1 buffer, Int32 bitsOffset)
		System.Int32 m_Length = this.Entities.m_Length

		[instruction error - managed method being called is null]
		  = this.

		[instruction error - managed method being called is null]
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> entities = this.Entities

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<Unity.Entities.Entity>(entities) //(NativeArray`1 nativeArray)

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Entity>()
		System.Int32 local13 = int32 * m_Length

		.WriteBytes(unsafeReadOnlyPtr, local13) //(Void* data, Int32 bytesToWrite)
		Unity.Collections.NativeArray`1<ProjectM.PrefabGUID> prefabGuids = this.PrefabGuids

		System.Void* unsafeReadOnlyPtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<ProjectM.PrefabGUID>(prefabGuids) //(NativeArray`1 nativeArray)

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.PrefabGUID>()
		System.Int32 local18 = int322 * m_Length
		local13 = local18

		.WriteBytes(unsafeReadOnlyPtr2, local13) //(Void* data, Int32 bytesToWrite)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> networkIds = this.NetworkIds

		System.Void* unsafeReadOnlyPtr3 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<ProjectM.Network.NetworkId>(networkIds) //(NativeArray`1 nativeArray)

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Network.NetworkId>()
		System.Int32 local23 = int323 * m_Length
		local13 = local23

		.WriteBytes(unsafeReadOnlyPtr3, local13) //(Void* data, Int32 bytesToWrite)
		System.Int32 16 = 16
		System.Int32 2 = 2

		..ctor(16, 2) //(Int32 initialCapacity, Allocator allocator)
		System.Int32 16 = 16
		System.Int32 2 = 2

		..ctor(16, 2) //(Int32 initialCapacity, Allocator allocator)

		if ( > local3)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (constant44 != 0)
		        Unity.Collections.NativeHashSet`1<System.Int32> networkedComponentSet = this.NetworkedComponentSet

		        UnsafeChunkUtility.GetComponentsInArchetypeWithIncludeFilter()

		        .Clear()

		        System.Int32 length = .Length

		        if (length > 0)

		            Unity.Entities.ComponentType item = .Item
		            System.Int32 local31 = item.TypeIndex

		            System.Int32 item2 = .Item
		            ulong local33 = 0

		            System.Int32 indexInTypeArray = UnsafeChunkUtility.GetIndexInTypeArray()

		            [instruction error - managed method being called is null]

		            .Add()
		            local3 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        [instruction error - managed method being called is null]
		    endif
            

		    System.Int32 count = .Count

		    System.Int32 length3 = .Length
		    m_Length = length3

		    [instruction error - managed method being called is null]
		    count = m_Length

		    [instruction error - managed method being called is null]

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_183697DD8
            endif

		    T item3 = .Item
		      = .

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( != 0)
                goto INSN_183697D0F
            endif
		    ulong local50 = 0

		    System.Void* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype()

		    .WriteBytes(componentArrayFromIndexInArchetype, local50) //(Void* data, Int32 bytesToWrite)

		    INSN_183697D0F:

		    SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		    System.Int32 m_Length2 = untypedBufferAccessor.m_Length

		    if (count <= 0)
                goto INSN_183697DBB
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    .WriteBytes()
		    local3 += 1

		    INSN_183697DBB:
		    local3 += 1

		    System.Int32 length5 = .Length

		    INSN_183697DD8:
		    local3 += 1
		    local3 += 32
		endif
        

		Unity.Collections.NativeArray`1<TValue> valueArray = .GetValueArray()

		[instruction error - managed method being called is null]

		while (local3 < )

		    [instruction error - managed method being called is null]

		    .Write(local2) //(Byte source)
		    local3 += 1
		endwhile
        
		Unity.Collections.NativeArray`1<System.Int32> netBufferLengthBitsResult = this.NetBufferLengthBitsResult
		netBufferLengthBitsResult.m_Buffer = local2
		throw new System.MissingMethodException()

		if (local69 != 0)
            goto INSN_183697EE6
        endif
		return

		INSN_183697EE6:


