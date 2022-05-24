Type: SerializeUserNetBufferJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Void Execute(Unity.Entities.ArchetypeChunk batchInChunk, System.Int32 batchIndex)
		System.Int32 2 = 2

		System.Boolean boolean = base.System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = this.GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ConnectedUser> connectedUserType = this.ConnectedUserType

		Unity.Collections.NativeArray`1<ProjectM.Network.ConnectedUser> nativeArray2 = this.GetNativeArray<ProjectM.Network.ConnectedUser>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.User> userType = this.UserType

		Unity.Collections.NativeArray`1<ProjectM.Network.User> nativeArray3 = this.GetNativeArray<ProjectM.Network.User>()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray4 = this.GetNativeArray<Unity.Transforms.Translation>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserDestroyedEntityBuffer> destroyedEntityBufferType = this.DestroyedEntityBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.UserDestroyedEntityBuffer> bufferAccessor = this.GetBufferAccessor<ProjectM.Network.UserDestroyedEntityBuffer>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserNetBuffer> userNetBufferType = this.UserNetBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.UserNetBuffer> bufferAccessor2 = this.GetBufferAccessor<ProjectM.Network.UserNetBuffer>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserEntityNetworkState> userEntityNetworkStateType = this.UserEntityNetworkStateType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.UserEntityNetworkState> bufferAccessor3 = this.GetBufferAccessor<ProjectM.Network.UserEntityNetworkState>()

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
		    ulong local22 = 0
		    ulong local23 = 0
		    System.Int64 local24 = 0x800
		    System.Int32 2 = 2

		    ..ctor(local24, 2, local23) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		    this.EntityDataArray = local22
		endif
        

		System.Boolean isCreated2 = .IsCreated

		if (isCreated2 != False)
            goto INSN_180201C64
        endif
		ulong local27 = 0
		System.Int64 local28 = 256
		System.Int32 2 = 2

		..ctor(local28, 2) //(Int32 initialCapacity, Allocator allocator)
		this.EntitiesInPackage = local27

		INSN_180201C64:

		System.Boolean isCreated3 = .IsCreated

		if (isCreated3 != False)
            goto INSN_180201CAB
        endif
		ulong local30 = 0
		System.Int32 32 = 32
		System.Int32 2 = 2

		..ctor(32, 2) //(Int32 initialCapacity, Allocator allocator)
		this.HardReffedInPackage = local30

		INSN_180201CAB:

		System.Boolean isCreated4 = .IsCreated

		if (isCreated4 != False)
            goto INSN_180201CF5
        endif
		ulong local32 = 0
		System.Int32 16 = 16
		System.Int32 2 = 2

		..ctor(16, 2) //(Int32 initialCapacity, Allocator allocator)
		this.HardReffedForThisEntity = local32

		INSN_180201CF5:

		System.Boolean isCreated5 = .IsCreated

		if (isCreated5 != False)
            goto INSN_180201D41
        endif
		ulong local34 = 0
		System.Int64 local35 = 128
		System.Int32 2 = 2

		..ctor(local35, 2) //(Int32 capacity, Allocator allocator)
		this.EntitiesReferencedPerEntity = local34

		INSN_180201D41:
		ulong local36 = 0

		if ( <= local36)
            goto INSN_180201F6B
        endif

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		this.MakePacket()
		local36 += 1
		local10 += 1

		INSN_180201F6B:

		System.Int32 capacity = .Capacity

		if (capacity <= 256)
            goto INSN_180201FF6
        endif

		System.Int32 capacity2 = .Capacity

		System.String string = System.String.Format("EntitiesInPackage increased capacity to: {0}", capacity2) //(String format, Object arg0)

		UnityEngine.Debug.LogWarning(string) //(Object message)

		INSN_180201FF6:

		System.Int32 capacity3 = .Capacity

		if (capacity3 <= 32)
            goto INSN_18020207F
        endif

		System.Int32 capacity4 = .Capacity

		System.String string2 = System.String.Format("HardReffedInPackage increased capacity to: {0}", capacity4) //(String format, Object arg0)

		UnityEngine.Debug.LogWarning(string2) //(Object message)

		INSN_18020207F:

		System.Int32 capacity5 = .Capacity

		if (capacity5 <= 16)
            goto INSN_1802020F8
        endif

		System.Int32 capacity6 = .Capacity

		System.String string3 = System.String.Format("HardReffedForThisEntity increased capacity to: {0}", capacity6) //(String format, Object arg0)

		UnityEngine.Debug.LogWarning(string3) //(Object message)

		INSN_1802020F8:

		System.Int32 capacity7 = .Capacity

		if (capacity7 <= 128)
            goto INSN_18020217B
        endif

		System.Int32 capacity8 = .Capacity

		System.String string4 = System.String.Format("EntitiesReferencedPerEntity increased capacity to: {0}", capacity8) //(String format, Object arg0)

		UnityEngine.Debug.LogWarning(string4) //(Object message)

		INSN_18020217B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Void MakePacket(ProjectM.Network.NetProfilerData/ParallelJobWriter& netProfiler, ProjectM.Network.User& user, ProjectM.Network.ConnectedUser connectedUser, Unity.Entities.Entity userEntity, Unity.Mathematics.float3 userPosition, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserNetBuffer> userNetBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> userEntityNetworkState, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserDestroyedEntityBuffer> destroyedEntityBuffer)
		System.Int32 88 = 88
		ulong local11 = 0

		..ctor()

		.BeginPacket()
		user.BufferPositionBits = 0

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		..ctor()
		ulong local23 = 0

		.Write(local23) //(Byte source)

		[instruction error - managed method being called is null]
		System.Int32 m_Length = nativeArray.m_Length

		this.SerializeEntities()
		System.Int32 lastFullyAckedFrame = user.LastFullyAckedFrame
		user.LastFullyAckedFrame = lastFullyAckedFrame
		user.BufferPositionBits = local27

		lastFullyAckedFrame.FinalizePacket()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Boolean ShouldSerialize(ProjectM.Network.PacketBookkeeperWriter& packetBookkeeperWriter, Unity.Collections.NativeArray`1<ProjectM.Network.UserEntityNetworkState>& userEntityNetworkStates, System.Int32 attachedParentIndex)

		if (attachedParentIndex != -1)
		    Unity.Collections.NativeArray`1<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization> attachParentPrioritization = this.AttachParentPrioritization

		    System.Boolean boolean = packetBookkeeperWriter.EntityInPacket()

		    if (boolean == False)

		        ProjectM.Network.UserEntityNetworkState elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Network.UserEntityNetworkState>()

		        if (elementAsReadonlyRef.Generation == constant5)
		        endif
                
		    else
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Void SerializeEntities(ProjectM.Network.NetProfilerData/ParallelJobWriter& netProfiler, Unity.Entities.Entity userEntity, Unity.Mathematics.float3 userPosition, Stunlock.Network.NetBufferOut& finalNetBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> userEntityNetworkStateBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserDestroyedEntityBuffer> destroyedEntityBuffer, ProjectM.Network.PacketBookkeeperWriter& packetBookkeeperWriter, System.Int32& lastFullyAckedFrame)
		ulong local10 = 0
		ulong local11 = 0

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		ulong local17 = 0

		..ctor(local11, local17) //(NativeArray`1 buffer, Int32 bitsOffset)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		.Clear()

		.Clear()

		.Clear()
		ulong local19 = 0

		System.Int32 length = .Length

		if (length > 0)

		    if ( != 200)

		        ProjectM.Network.UserDestroyedEntityBuffer item = .Item

		        T item2 = .Item
		        System.Int32 serverFrame = this.ServerFrame

		        if ( != serverFrame)

		            if ( == serverFrame)
		                local19.m_value = constant45
		            endif
                    

		            if (local10 != 0)
                        goto INSN_180202AB5
                    endif

		            ProjectM.Network.NetworkSnapshot item3 = .Item

		            .Clear()

		            ProjectM.Network.FrameChanged item4 = .Item

		            System.Boolean boolean = this.SerializeEntity()

		            if (boolean == False)
                        goto INSN_180202A8E
                    endif
		            boolean -= local10

		            if (boolean <= False)
                        goto INSN_18020297B
                    endif
		            System.Int64 local30 = 5
		            System.Object[] local31 = new System.Object[5]
		            local31[0] = local32
		            local31[1] = local33
		            local31[2] = local34
		            local31[3] = local35
		            local31[4] = local36

		            System.String string = System.String.Format("Serialized destroyed entity PrefabGuid: {0} EntityId: ({1}:{2}) was bigger ({3}) than our maximum entity size ({4}). Please optimize!", local31) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_18020297B:
		              = string.

		            .Clear()
		             += string

		            System.Boolean boolean2 = this.TryHandleSerializedEntity()

		            if (boolean2 == False)
                        goto INSN_180202AE0
                    endif

		            System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		            if (int32 <= -1)
                        goto INSN_180202A05
                    endif

		            .RemoveAtSwapBack(int32) //(Int32 index)

		            INSN_180202A05:
		            ulong local45 = 0

		            System.Int32 length2 = .Length

		            if (length2 <= 0)
                        goto INSN_180202A65
                    endif

		            Unity.Entities.Entity item5 = .Item

		            .Add(local45) //(T& value)
		            local45 += 1

		            System.Int32 length3 = .Length

		            INSN_180202A65:

		            .Add()

		            .AddDestroyed()

		            INSN_180202A8E:
		            length3.m_value = constant45
		        endif
                
		        local19 += 1

		        System.Int32 length4 = item2.Length

		        if (local19 >= length4)
                    goto INSN_180202B39
                endif

		        INSN_180202AE0:
		        local10 += 1
		          = length4.

		        System.Int32 length5 = .Length

		        System.Int32 int322 = ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob.CalculatePacketSizeInBits()

		        if (local10 >= 5)
                    goto INSN_180202B2A
                endif

		        if (int322 <= 0x1900)
                    goto INSN_180202AAD
                endif

		        INSN_180202B2A:
		    endif
            
		      = length.

		    System.Int32 length6 = .Length
		    System.Int32 0 = 0

		    System.Int32 int323 = ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob.CalculatePacketSizeInBits(0, length6) //(Int32 netBufferBits, Int32 entitiesReferencedEntityCount)

		    if (int323 >= 0x1F40)
                goto INSN_180202E0D
            endif

		    Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		    if (nativeArray2 <= 0)
                goto INSN_180202CDE
            endif

		    while ( != 200)
		          = userEntity.

		        System.Int32 length7 = .Length
		        System.Int32 0 = 0

		        System.Int32 int324 = ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob.CalculatePacketSizeInBits(0, length7) //(Int32 netBufferBits, Int32 entitiesReferencedEntityCount)
		          = .

		        System.Boolean boolean3 = this.ShouldSerialize()

		        if (boolean3 != False)

		            this.Serialize()
		        endif
                
		        boolean3 += 1
		    endwhile
            

		    INSN_180202CDE:

		    if ( != 0)
                goto INSN_180202E0D
            endif

		    Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		    Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()
		    ulong local74 = 0

		    if (local60 <= 0)
                goto INSN_180202E0D
            endif

		    while ( != 200)
		          = .

		        System.Boolean boolean4 = this.ShouldSerialize()

		        if (boolean4 != False)

		            this.Serialize()
		        endif
                
		        local74 += 1
		    endwhile
            

		    INSN_180202E0D:
		    ulong local84 = 0

		    System.Int32 length8 = .Length

		    if (length8 <= 0)
                goto INSN_180202F2F
            endif

		    Unity.Entities.Entity item8 = .Item

		    ProjectM.Network.NetworkId item9 = .Item

		    ProjectM.PrefabGUID item10 = .Item

		    ProjectM.Network.NetworkSnapshot item11 = .Item

		    this.SerializeEntityHeader()
		    item9 -= local60
		    System.Int32 local96 = item9.Index
		      = .

		    Unity.Assertions.Assert.AreEqual()
		    local84 += 1

		    System.Int32 length9 = .Length

		    INSN_180202F2F:

		    System.Int32 length10 = .Length

		    System.Int32 length11 = .Length
		    length10 += length11

		    ProjectM.Network.NetworkSync.WriteTerrainChunk()

		    local60.WritePadBits()

		    local60.Write(length10) //(Byte source)

		    System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()

		    System.Void* unsafePtr2 = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()

		    System.Int32 lengthBytes = local60.LengthBytes
		    length10 = lengthBytes

		    System.Int32 lengthBytes2 = local60.LengthBytes

		    System.Int32 lengthBytes3 = local60.LengthBytes
		    local60 -= lengthBytes2

		    System.Buffer.MemoryCopy()
		      = .

		    System.Int32 lengthBytes4 = unsafePtr.LengthBytes
		    local60. = unsafePtr
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Void Serialize(ProjectM.Network.NetProfilerData/ParallelJobWriter& netProfiler, Stunlock.Network.NetBufferOut& finalNetBuffer, ProjectM.Network.PacketBookkeeperWriter& packetBookkeeperWriter, System.Int32& lastFullyAckedFrame, ProjectM.Terrain.TerrainChunk userChunk, Stunlock.Network.NetBufferOut& netBufferEntityData, Unity.Collections.NativeArray`1<ProjectM.Network.UserEntityNetworkState>& userEntityNetworkStates, System.Int32& packetIsFullCount, System.Boolean& packetIsFull, ProjectM.Network.NetworkId networkId)
		ulong local11 = 0

		System.Boolean boolean = .TryGetValue(netProfiler, local11) //(TKey key, TValue& item)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local11) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(local11) //(Entity entity)

		        if (boolean3 != False)

		            ProjectM.Network.FrameChanged item = .Item
		            System.Int32 local16 = item.Value

		            if (constant35 != 0)

		                if (constant35 >= constant39)
                            goto INSN_1802167E8
                        endif

		                if (constant35 >= local16)
                            goto INSN_1802167E8
                        endif
		                item.Value = constant35
		            else
		            endif
                    
		            System.Int32 serverFrame = this.ServerFrame
		            ulong local18 = 0
		            serverFrame.m_value = local18

		            if (constant41 != local11)
                        goto INSN_180216BAF
                    endif

		            ProjectM.Network.NetworkSnapshot item2 = .Item

		            ProjectM.PrefabGUID item3 = .Item
		            System.Int32 local21 = item3.GuidHash

		            .Clear()

		            System.Boolean boolean4 = this.SerializeEntity()

		            if (boolean4 == False)
                        goto INSN_180216B91
                    endif
		             -= 

		            if ( <= 0x1900)
                        goto INSN_180216A85
                    endif
		            System.Int64 local23 = 5
		            System.Object[] local24 = new System.Object[5]
		            local24[0] = local25
		            local24[1] = local26
		            local24[2] = local27
		            local24[3] = local28
		            local24[4] = local29

		            System.String string = System.String.Format("Serialized entity PrefabGuid: {0} EntityId: ({1}:{2}) was bigger ({3}) than our maximum entity size ({4}). Please optimize!", local24) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_180216A85:

		            .Clear()
		              = local27.
		              = string.

		            System.Boolean boolean5 = this.TryHandleSerializedEntity()

		            if (boolean5 == False)
                        goto INSN_180216BE5
                    endif

		            System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>()

		            if (int32 <= -1)
                        goto INSN_180216B08
                    endif

		            .RemoveAtSwapBack(int32) //(Int32 index)

		            INSN_180216B08:

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_180216B69
                    endif

		            Unity.Entities.Entity item4 = .Item

		            .Add(local11) //(T& value)
		            local11 += 1

		            System.Int32 length2 = .Length

		            INSN_180216B69:

		            .Add(local11) //(T& value)

		            .AddEntity(local11) //(NetworkId networkId)

		            INSN_180216B91:

		            INSN_180216BAF:
		            return

		            INSN_180216BE5:
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Int32 length3 = .Length

		            System.Int32 int322 = ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob.CalculatePacketSizeInBits()

		            if (int322 <= 0x1900)
                        goto INSN_180216BAF
                    endif
		        endif
                

		        ProjectM.PrefabGUID item5 = .Item
		        System.Int32 local44 = item5.GuidHash

		        System.String string2 = System.String.Format("No NetworkSnapshot component on networked entity. Entity: {0},{1}, PrefabGUID: {2}", local45, local46, local47) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogError(string2) //(Object message)
		    endif
            

		    System.String string3 = System.String.Format("No PrefabGUID component on networked entity. Entity: {0},{1}", local50, local51) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		endif
        

		System.String string4 = System.String.Format("NetworkId ({0}, {1}) doesn't exist in the NetworkIdLookup.", boolean, boolean) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string4) //(Object message)
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Boolean TryHandleSerializedEntity(System.Int32 netBufferLengthBits, Unity.Collections.NativeArray`1<ProjectM.Network.UserEntityNetworkState> userEntityNetworkStates, Unity.Entities.Entity entity, ProjectM.PrefabGUID entityPrefabGuid)

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()

		if ( > 0)

		    while ( == 1)

		        System.Boolean boolean = .TryGetValue()

		        if (boolean != False)

		            System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		            if (boolean2 == False)

		                System.Boolean boolean3 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		                if (boolean3 == False)

		                    [instruction error - managed method being called is null]

		                    if (boolean3 == False)

		                        System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		                        if (boolean4 != False)

		                            if (boolean4 != False)

		                                if (boolean4 == constant22)
                                            goto INSN_18021715A
                                        endif
		                            endif
                                    

		                            INSN_18021715A:

		                            .Add()
		                        else

		                            System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		                            if (boolean5 == False)

		                                System.String string = System.String.Format("Hard referenced {0}:{1} doesn't have a NetworkId. HardReffed for: {2}", boolean5, boolean5, boolean5) //(String format, Object arg0, Object arg1, Object arg2)
		                            else
		                                System.Int64 local19 = 4
		                                System.Object[] local20 = new System.Object[4]
		                                local20[0] = local21
		                                local20[1] = local22

		                                ProjectM.PrefabGUID item = .Item
		                                local20[2] = local24
		                                local20[3] = local25

		                                System.String string2 = System.String.Format("Hard referenced {0}:{1} doesn't have a NetworkId (PrefabGUID: {2}). HardReffed for: {3}", local20) //(String format, Object[] args)
		                            endif
                                    

		                            UnityEngine.Debug.LogError(string2) //(Object message)
		                        endif
                                
		                        local25 += 1
		                        netBufferLengthBits += 8
		                         += 1
		                    endwhile
                            
		                    goto INSN_18021737E
                            
		                endif
                        

		                System.Int32 length = .Length

		                System.Int32 length2 = .Length
		                length += length2

		                System.Boolean boolean6 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		                if (boolean6 == False)
                            goto INSN_1802173E9
                        endif

		                INSN_1802173E9:

		                System.Int32 int32 = ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob.CalculatePacketSizeInBits(netBufferLengthBits, length) //(Int32 netBufferBits, Int32 entitiesReferencedEntityCount)

		                if (int32 >= 0x1F40)
                            goto INSN_18021741C
                        endif

		                System.Int32 length3 = .Length
		                length3 += length

		                if (length3 >= 255)
                            goto INSN_18021741C
                        endif

		                INSN_18021741C:
		                ulong local37 = 0
		                return local37
		                throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	static System.Int32 CalculatePacketSizeInBits(System.Int32 netBufferBits, System.Int32 entitiesReferencedEntityCount)
		  = .
		 += NetworkSync
		return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Boolean SerializeEntity(Stunlock.Network.NetBufferOut& netBufferEntityData, ProjectM.Terrain.TerrainChunk userChunk, Unity.Entities.Entity entity, ProjectM.Network.NetworkId& networkId, ProjectM.Network.UserEntityNetworkState& userEntityNetworkState, ProjectM.Network.NetworkSnapshot& networkSnapshot, ProjectM.Network.NetProfilerData/ParallelJobWriter& netProfiler, System.Int32 entityLastFrameChanged, System.Boolean isDestroySnapshot, ProjectM.PrefabGUID prefabGuid)
		System.Single local12 =  * 0.033333335

		ProjectM.Network.NetworkedSettings item = .Item
		System.Int32 serverFrame = this.ServerFrame

		if ( != 0)

		    if ( == serverFrame)

		        if (serverFrame >= 255)
                    goto INSN_18021637C
                endif
		        serverFrame += 1
		    else
		        . = 4294967295
		        . = 1
		        . = 1
		    endif
            
		    System.Boolean local15 =  < 

		    if ( != null)
                goto INSN_1802163D2
            endif

		    if ( == 0)
                goto INSN_1802163D2
            endif

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean == False)
                goto INSN_18021657D
            endif

		    INSN_1802163D2:

		    this.SerializeEntityHeader()

		    if ( >= )
                goto INSN_18021657B
            endif
		    ulong local24 = 0
		    Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.EntitySyncType> entitiesReferencedPerEntity = this.EntitiesReferencedPerEntity

		    this..ctor()

		    this.SerializeEntity()
		    ulong local31 = 0

		    ..ctor()
		    System.Int64 local33 = 0x1F40
		    System.Int32 local34 = entity.Index
		    local34 -= 
		    ulong local35 = 0

		    System.Int32 int32 = .WriteRangedInteger(local35, local33, local33) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 local39 = entity.Index

		    ..ctor(local31, local39) //(NativeArray`1 buffer, Int32 bitsOffset)

		    INSN_18021657B:
		    System.Int64 local40 = 1

		    INSN_18021657D:
		    return local40



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Void SerializeEntityHeader(ProjectM.Network.NetProfilerData/ParallelJobWriter& netProfiler, Stunlock.Network.NetBufferOut& netBufferEntityData, Unity.Entities.Entity entity, ProjectM.Network.NetworkId networkId, System.Boolean isDestroySnapshot, System.Boolean entityHasChanges, System.Boolean sendFullNetworkIdAndGuid, System.Boolean isHardReffed, System.Int32& serializedBitsPosition)

		netBufferEntityData.Write()

		netBufferEntityData.Write()

		netBufferEntityData.Write()

		netBufferEntityData.Write()

		if ( == 0)

		    ProjectM.Network.NetworkSync.WriteNetworkId()
		else

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    ProjectM.PrefabGUID item = .Item
		    System.Int32 local18 = item.GuidHash

		    netBufferEntityData.Write(local18) //(Int32 source)
		endif
        

		if ( == 0)
            goto INSN_1802031D1
        endif

		INSN_1802031D1:

		if ( == 0)
            goto INSN_180203200
        endif
		ulong local21 = 0
		ulong local23 = 0

		System.Int32 int32 = netBufferEntityData.WriteRangedInteger(local23, 0x1F40, local21) //(Int32 min, Int32 max, Int32 value)

		INSN_180203200:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob
	System.Void SerializeEntity(Stunlock.Network.NetBufferOut& netBufferEntityData, ProjectM.Network.SerializeEntityParams& data)


