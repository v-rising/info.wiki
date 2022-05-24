Type: AddAttachedJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddAttachedJob
	System.Void Execute(Unity.Entities.ArchetypeChunk batchInChunk, System.Int32 batchIndex)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
		    ulong local6 = 0
		    System.Int32 32 = 32
		    System.Int32 2 = 2

		    ..ctor(32, 2) //(Int32 initialCapacity, Allocator allocator)
		    this._UsersCachedList = local6
		endif
        
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Attached> attachedType = this.AttachedType

		Unity.Collections.NativeArray`1<ProjectM.Attached> nativeArray = .GetNativeArray<ProjectM.Attached>()

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray2 = .GetNativeArray<ProjectM.Network.NetworkId>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType = this.UpToDateUserBitMaskType

		System.Boolean boolean = batchInChunk.Has<ProjectM.Network.UpToDateUserBitMask>(upToDateUserBitMaskType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType2 = this.UpToDateUserBitMaskType

		Unity.Collections.NativeArray`1<ProjectM.Network.UpToDateUserBitMask> nativeArray3 = .GetNativeArray<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> nativeArray4 = .Reinterpret<ProjectM.Network.UserBitMask128>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBufferType = this.OnlySyncToUserBufferType

		System.Boolean boolean2 = batchInChunk.Has<ProjectM.Network.UpToDateUserBitMask>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBufferType2 = this.OnlySyncToUserBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.OnlySyncToUserBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Network.OnlySyncToUserBuffer>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AttachParentId> attachParentIdType = this.AttachParentIdType

		System.Boolean boolean3 = batchInChunk.Has<ProjectM.AttachParentId>(attachParentIdType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AttachParentId> attachParentIdType2 = this.AttachParentIdType

		Unity.Collections.NativeArray`1<ProjectM.AttachParentId> nativeArray5 = .GetNativeArray<ProjectM.AttachParentId>()

		if (local4 >= )
            goto INSN_1846C9D8A
        endif
		 += local4

		[instruction error - managed method being called is null]

		if (local9 != 0)
            goto INSN_1846C9D2A
        endif

		if (local12 > 0xFFFFE)
            goto INSN_1846C9D2A
        endif

		if ( == 0)
            goto INSN_1846C9A68
        endif
		local4 += local4
		ulong local33 = 0

		INSN_1846C9A68:

		.Clear()
		Unity.Collections.NativeList`1<System.Byte> _UsersCachedList = this._UsersCachedList

		.GetUsers(_UsersCachedList) //(NativeList`1 users)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1846C9CAD
        endif

		if ( == 0)
            goto INSN_1846C9B1B
        endif
		Unity.Collections.NativeList`1<System.Byte> _UsersCachedList2 = this._UsersCachedList

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		this.RemoveOnlySyncToUserFromUserList()

		INSN_1846C9B1B:

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_1846C9C0F
        endif

		System.Byte current = .Current
		System.Int16 attachedDepth = this.AttachedDepth

		.Enqueue()

		INSN_1846C9C0F:
		local4 += 1
		ulong local53 = 0

		.Dispose()

		if (local4 != 0)
            goto INSN_1846C9DBB
        endif

		if (local4 == 0)
            goto INSN_1846C9CAD
        endif
		System.Int32 -1 = 4294967295

		INSN_1846C9CAD:

		if ( == 0)
            goto INSN_1846C9D82
        endif
		local4 += 1

		INSN_1846C9D2A:

		ProjectM.Network.PrioritizeSystem.LogNetworkIdError()

		INSN_1846C9D82:
		local4 += 1

		INSN_1846C9D8A:
		return

		INSN_1846C9DBB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddAttachedJob
	System.Void RemoveOnlySyncToUserFromUserList(Unity.Collections.NativeList`1<System.Byte> userList, Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBuffer)

		System.Int32 length = userList.Length

		System.Byte item = userList.Item
		ulong local7 = 0

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> dynamicBuffer = .Reinterpret<Unity.Entities.Entity>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (boolean == False)

		    userList.RemoveAt(length) //(Int32 index)
		endif
        
		return


