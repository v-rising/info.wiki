Type: AddAlwaysSyncToUsersJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddAlwaysSyncToUsersJob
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
        

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> nativeArray = .GetNativeArray<ProjectM.Network.NetworkId>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.NetworkedSettings> networkedSettingsType = this.NetworkedSettingsType

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkedSettings> nativeArray2 = .GetNativeArray<ProjectM.Network.NetworkedSettings>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType = this.UpToDateUserBitMaskType

		System.Boolean boolean = batchInChunk.Has<ProjectM.Network.UpToDateUserBitMask>(upToDateUserBitMaskType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType2 = this.UpToDateUserBitMaskType

		Unity.Collections.NativeArray`1<ProjectM.Network.UpToDateUserBitMask> nativeArray3 = .GetNativeArray<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> nativeArray4 = .Reinterpret<ProjectM.Network.UserBitMask128>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBufferType = this.OnlySyncToUserBufferType

		System.Boolean boolean2 = batchInChunk.Has<ProjectM.Network.UpToDateUserBitMask>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OnlySyncToUserBuffer> onlySyncToUserBufferType2 = this.OnlySyncToUserBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.OnlySyncToUserBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Network.OnlySyncToUserBuffer>()
		System.Int64 local25 = 0xFFFFFFFF

		while (local4 < )

		    [instruction error - managed method being called is null]

		    if (local12 == 0)

		        if (local9 <= 0xFFFFE)

		            if ( == local12)
		                ProjectM.Network.UserBitMask128 allUsersBitMask = this.AllUsersBitMask
		            else
		                ulong local28 = 0

		                Unity.Entities.DynamicBuffer`1<T> item = .Item

		                System.Int32 length = .Length

		                if (length > 0)

		                    System.Int32 length2 = .Length

		                    if (length2 > 0)

		                        ProjectM.Network.OnlySyncToUserBuffer item2 = .Item

		                        System.Boolean boolean3 = .TryGetUserIndexFromEntity()

		                        if (boolean3 != False)

		                            .SetUserBit(local4) //(Int32 userIndex)
		                        endif
                                
		                        local4 += 1

		                        System.Int32 length3 = .Length
		                    endif
                            
		                endif
                        

		                if ( == 0)
                            goto INSN_1846C9247
                        endif
		                local4 += local4
		                ulong local38 = 0

		                INSN_1846C9247:

		                .Clear()
		                Unity.Collections.NativeList`1<System.Byte> _UsersCachedList = this._UsersCachedList

		                .GetUsers(_UsersCachedList) //(NativeList`1 users)

		                System.Int32 length4 = .Length

		                if (length4 <= 0)
                            goto INSN_1846C9459
                        endif

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean4 = .MoveNext()

		                if (boolean4 == False)
                            goto INSN_1846C936C
                        endif

		                System.Byte current = .Current

		                .Enqueue()

		                INSN_1846C936C:
		                local4 += 1
		                ulong local51 = 0
		                System.Int32 -1 = 4294967295

		                .Dispose()

		                if (local49 != 0)
                            goto INSN_1846C9488
                        endif

		                if (local4 == 0)
                            goto INSN_1846C9459
                        endif
		                System.Int32 -1 = 4294967295

		                if ( != 536)
                            goto INSN_1846C9459
                        endif
		                local4 += 1
		            endwhile
                    
		            goto INSN_1846C9466
                    

		            ProjectM.Network.PrioritizeSystem.LogNetworkIdError()

		            INSN_1846C9459:
		            local4 += 1

		            INSN_1846C9466:
		            return

		            INSN_1846C9488:


