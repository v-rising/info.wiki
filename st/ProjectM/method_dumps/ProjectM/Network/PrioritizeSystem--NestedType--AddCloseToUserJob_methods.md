Type: AddCloseToUserJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddCloseToUserJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
		    ulong local7 = 0
		    System.Int32 32 = 32
		    System.Int32 2 = 2

		    ..ctor(32, 2) //(Int32 initialCapacity, Allocator allocator)
		    this._UsersCachedList = local7
		endif
        

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .GetNativeArray<Unity.Transforms.Translation>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkId> networkIdType = this.NetworkIdType

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray2 = .GetNativeArray<ProjectM.Network.NetworkId>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkedSettings> networkedSettingsType = this.NetworkedSettingsType

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkedSettings> nativeArray3 = .GetNativeArray<ProjectM.Network.NetworkedSettings>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType = this.UpToDateUserBitMaskType

		System.Boolean boolean = chunk.Has<ProjectM.Network.UpToDateUserBitMask>(upToDateUserBitMaskType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType2 = this.UpToDateUserBitMaskType

		Unity.Collections.NativeArray`1<ProjectM.Network.UpToDateUserBitMask> nativeArray4 = .GetNativeArray<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> nativeArray5 = .Reinterpret<ProjectM.Network.UserBitMask128>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBufferType = this.OnlySyncToUserBufferType

		System.Boolean boolean2 = chunk.Has<ProjectM.Network.UpToDateUserBitMask>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBufferType2 = this.OnlySyncToUserBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.OnlySyncToUserBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Network.OnlySyncToUserBuffer>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AttachParentId> attachParentIdType = this.AttachParentIdType

		System.Boolean boolean3 = chunk.Has<ProjectM.AttachParentId>(attachParentIdType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AttachParentId> attachParentIdType2 = this.AttachParentIdType

		Unity.Collections.NativeArray`1<ProjectM.AttachParentId> nativeArray6 = .GetNativeArray<ProjectM.AttachParentId>()
		System.Int64 local34 = 0xFFFFFFFF

		while (local5 < )
		     += local5
		    ulong local35 = 0

		    [instruction error - managed method being called is null]

		    if (local16 == 0)

		        if (local13 <= 0xFFFFE)

		            ProjectM.Network.UserBitMask128 usersAsUserBitMask = .GetUsersAsUserBitMask()

		            if ( != 0)
		                local5 += local5
		                ulong local40 = 0
		            endif
                    

		            .Clear()
		            Unity.Collections.NativeList`1<System.Byte> _UsersCachedList = this._UsersCachedList

		            .GetUsers(_UsersCachedList) //(NativeList`1 users)

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_1846CA71F
                    endif

		            if ( == 0)
                        goto INSN_1846CA5B1
                    endif
		            Unity.Collections.NativeList`1<System.Byte> _UsersCachedList2 = this._UsersCachedList

		            Unity.Entities.DynamicBuffer`1<T> item = .Item

		            this.RemoveOnlySyncToUserFromUserList()

		            INSN_1846CA5B1:

		            Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean4 = .MoveNext()

		            if (boolean4 == False)
                        goto INSN_1846CA693
                    endif

		            System.Byte current = .Current

		            .Enqueue()

		            INSN_1846CA693:
		            local5 += 1
		            ulong local58 = 0
		            System.Int32 -1 = 4294967295

		            .Dispose()

		            if (local5 != 0)
                        goto INSN_1846CA845
                    endif

		            if (local5 == 0)
                        goto INSN_1846CA71F
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1846CA71F:

		            if ( == 0)
                        goto INSN_1846CA80C
                    endif
		            local5 += 1
		        endwhile
                
		        goto INSN_1846CA819
                

		        ProjectM.Network.PrioritizeSystem.LogNetworkIdError()

		        INSN_1846CA80C:
		        local5 += 1

		        INSN_1846CA819:
		        return

		        INSN_1846CA845:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddCloseToUserJob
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


