Type: CreateEntitiesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem/CreateEntitiesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ReceivedPacket> receivedPacketType = this.ReceivedPacketType

		Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedPacket> nativeArray = .GetNativeArray<ProjectM.Network.ReceivedPacket>()

		Unity.Entities.BufferAccessor`1<ProjectM.Network.ReceivedPacketBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Network.ReceivedPacketBuffer>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    this.CreateEntities()
		    local10 += 1
		    local6. = count

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem/CreateEntitiesJob
	System.Void CreateEntities(ProjectM.Network.ReceivedPacket& packetMetaData, Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer> receivedPacketBuffer)
		ulong local4 = 0
		ulong local5 = 0

		T item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		System.Int32 currentFrame = this.CurrentFrame
		System.Single unscaledTime = this.UnscaledTime

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		System.Int32 lengthBits = packetMetaData.LengthBits

		..ctor()
		ulong local17 = 0

		[instruction error - managed method being called is null]
		System.Void* local18 = nativeArray.m_Buffer

		if (nativeArray > local17)
		    Unity.Entities.Entity clientNetworkStateEntity = this.ClientNetworkStateEntity

		    .set_Item(clientNetworkStateEntity, lengthBits) //(Entity entity, T value)

		    System.Int32 length = .Length

		    if (length == 4)
		        ulong local21 = 0

		        .RemoveAt(local21) //(Int32 index)
		    endif
            

		    System.Int32 int32 = .Add(local18) //(T elem)

		    System.Int32 length2 = .Length

		    if (length2 <= 4)
                goto INSN_18022DBD7
            endif

		    System.Int32 length3 = .Length

		    System.String string = System.String.Format("ReceivedServerFrames has length: {0} larger than: {1}", length3, local26) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_18022DBD7:

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Network.NetworkSync.ReadTerrainChunk(local4) //(NetBufferIn& netBuffer)

		    .ReadPadBits()

		    System.Byte byte = .ReadByte()

		    if (byte == constant67)
                goto INSN_18022DE72
            endif

		    ProjectM.Network.ReceivePacketSystem/EntityHeader entityHeader = ProjectM.Network.ReceivePacketSystem.ReadEntityHeader()
		    System.Boolean fullNetworkedIdAndPrefabGuid = entityHeader.FullNetworkedIdAndPrefabGuid

		    if (fullNetworkedIdAndPrefabGuid != False)
                goto INSN_18022DE27
            endif

		    System.Boolean boolean = .ContainsKey(local5) //(TKey key)

		    if (boolean == False)
                goto INSN_18022DD38
            endif

		    Unity.Entities.Entity item3 = .Item

		    System.Boolean boolean2 = .HasComponent(item3) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_18022DE4E
            endif

		    T item4 = .Item

		    if (item4 == 0)
                goto INSN_18022DE4E
            endif
		    ulong local43 = 0

		    this.EnableRecursive(item3) //(Entity entity)

		    INSN_18022DD38:

		    System.Boolean boolean3 = .TryGetValue(local5, local43) //(TKey key, TValue& item)

		    if (boolean3 == item3)
                goto INSN_18022DE4E
            endif

		    if ( == 0)
                goto INSN_18022DDB8
            endif

		    .set_Item(local5, item3) //(TKey key, TValue value)

		    .Add(local5) //(T& value)

		    INSN_18022DDB8:

		    System.String string2 = System.String.Format("Trying to spawn prefab but the prefab guid wasn't synced networkId: '{0},{1}'.", local45, local46) //(String format, Object arg0, Object arg1)
		    ulong local49 = 0

		    UnityEngine.Debug.Log(string2) //(Object message)

		    INSN_18022DE27:

		    .Add(local49) //(T& value)

		    INSN_18022DE4E:

		    INSN_18022DE72:
		    fullNetworkedIdAndPrefabGuid.m_value = string
		    return
		endif
        
		packetMetaData.Skip = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReceivePacketSystem/CreateEntitiesJob
	System.Void EnableRecursive(Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		ulong local4 = 0

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_18022E1A5
            endif

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		    ulong local8 = 0

		    ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		    .RemoveComponent()
		else

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.LinkedEntityGroup item2 = .Item

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		            Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		            ulong local17 = 0

		            ..ctor(componentType3, componentType4) //(ComponentType a, ComponentType b)

		            .RemoveComponent()
		        endif
                
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_18022E24D
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_18022E24D
        endif

		T item4 = .Item
		  = .

		this.EnableRecursive()
		local4 += 1

		System.Int32 length4 = this.Length

		INSN_18022E24D:
		return


