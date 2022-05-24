Type: DeserializeUserInputJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem/DeserializeUserInputJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.Network.ConnectedUser> nativeArray = .GetNativeArray<ProjectM.Network.ConnectedUser>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.DisconnectedTimer> disconnectedTimerType = this.DisconnectedTimerType

		Unity.Collections.NativeArray`1<ProjectM.Network.DisconnectedTimer> nativeArray2 = .GetNativeArray<ProjectM.Network.DisconnectedTimer>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.ServerNetworkState> serverNetworkStateType = this.ServerNetworkStateType

		Unity.Collections.NativeArray`1<ProjectM.Network.ServerNetworkState> nativeArray3 = .GetNativeArray<ProjectM.Network.ServerNetworkState>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Controller> controllerType = this.ControllerType

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray4 = .GetNativeArray<ProjectM.Controller>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.IncomingClientMessage> incomingClientMessageType = this.IncomingClientMessageType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.IncomingClientMessage> bufferAccessor = .GetBufferAccessor<ProjectM.Network.IncomingClientMessage>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.IncomingNetBuffer> incomingNetBufferType = this.IncomingNetBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.IncomingNetBuffer> bufferAccessor2 = .GetBufferAccessor<ProjectM.Network.IncomingNetBuffer>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserEntityNetworkState> networkStateBufferType = this.NetworkStateBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.UserEntityNetworkState> bufferAccessor3 = .GetBufferAccessor<ProjectM.Network.UserEntityNetworkState>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.InputCommandBufferElement> inputCommandBufferType = this.InputCommandBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.InputCommandBufferElement> bufferAccessor4 = .GetBufferAccessor<ProjectM.Network.InputCommandBufferElement>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.UserDestroyedEntityBuffer> userDestroyedEntityBufferType = this.UserDestroyedEntityBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.UserDestroyedEntityBuffer> bufferAccessor5 = .GetBufferAccessor<ProjectM.Network.UserDestroyedEntityBuffer>()
		ulong local23 = 0
		ulong local24 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = chunk.Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray5 = chunk.AsNativeArray()

		    Unity.Entities.DynamicBuffer`1<T> item2 = chunk.Item

		    System.Boolean isEmpty = chunk.IsEmpty

		    if (isEmpty == False)
		        ulong local31 = 0

		        System.Int32 length = chunk.Length

		        if (length > 0)

		            ProjectM.Network.IncomingClientMessage item3 = chunk.Item
		            System.UInt16 local34 = item3.BufferLengthBits

		            ProjectM.Network.IncomingClientMessage item4 = chunk.Item
		            ulong local36 = 0
		            System.UInt16 local37 = item4.BufferLengthBits

		            System.Int32 int32 = Stunlock.Network.NetUtility.BytesToHoldBits(local37) //(Int32 numBits)

		            Unity.Collections.NativeArray`1<T> subArray = .GetSubArray(local36, local34) //(Int32 start, Int32 length)

		            Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		            Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		            Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		            .DeserializeInput()
		            local31 += 1

		            System.Int32 length2 = .Length

		            UnityEngine.Debug.LogError("Tried to DeserializeInput but the buffer size does not match what we expected.") //(Object message)
		        endif
                

		        chunk.Clear()

		        chunk.Clear()
		    endif
            
		    this += 1
		    local24 += 1
		     += 20
		     += 4
		     += 8

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem/DeserializeUserInputJob
	System.Void DeserializeInput(System.Int32 chunkIndex, ProjectM.Network.ConnectedUser& connectedUser, ProjectM.Network.DisconnectedTimer& disconnectedTimer, ProjectM.Network.ServerNetworkState& serverNetworkState, ProjectM.Controller& controller, Unity.Collections.NativeArray`1<System.Byte> byteBuffer, System.Int32 packetSizeBits, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> networkStates, Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement> inputCommandBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserDestroyedEntityBuffer> userDestroyedEntities)
		ulong local11 = 0
		ulong local12 = 0
		System.Int64 local13 = 304
		ulong local14 = 0
		ulong local16 = 0

		..ctor(local12, local13, local16) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		[instruction error - managed method being called is null]

		System.Int32 positionInBytes = .PositionInBytes

		System.Int32 lengthBytes = .LengthBytes

		System.Int32 positionInBytes2 = .PositionInBytes
		lengthBytes -= positionInBytes2
		ulong local25 = 0

		System.UInt32 uInt32 = .HashData(positionInBytes, lengthBytes, local25) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		if (local14 == uInt32)

		    [instruction error - managed method being called is null]

		    System.Byte byte = .ReadByte()

		    if (byte != constant28)

		        [instruction error - managed method being called is null]

		        this.HandlePacketForUser()

		        if (byte == constant28)
		        endif
                

		        System.Boolean boolean = .ReadBoolean()

		        System.Boolean boolean2 = .ReadBoolean()
		        disconnectedTimer.IsInSafeSpace = boolean2

		        .ReadPadBits()
		          = lengthBytes.

		        if (boolean == False)
                    goto INSN_181C29BA3
                endif

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(local11) //(NetBufferIn& netBuffer)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_181C29AA1
                endif

		        T item = .Item

		        System.Boolean boolean4 = .TryGetValue(networkId, local14) //(TKey key, TValue& item)

		        .set_Item()

		        INSN_181C29AA1:

		        System.Boolean boolean5 = .ReadBoolean()

		        if (boolean5 == False)
                    goto INSN_181C29BA3
                endif

		        ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(local11) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]
		        System.Int32 local50 = networkId2.Index

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_181C29BA3
                endif

		        T item2 = .Item
		          = .
		          = .
		          = .

		        System.Boolean boolean7 = .TryGetValue(networkId2, local14) //(TKey key, TValue& item)

		        .set_Item()

		        INSN_181C29BA3:
		        ulong local55 = 0

		        System.Byte byte2 = .ReadByte()

		        if (byte2 == constant76)
                    goto INSN_181C29E01
                endif

		        ProjectM.Network.InputCommandBufferElement.DeserializeAim(local11, local55) //(NetBufferIn& netBuffer, InputCommandBufferElement& command)
		        ulong local58 = 0

		        ProjectM.Network.InputCommandBufferElement.Deserialize(local11, local55) //(NetBufferIn& netBuffer, InputCommandBufferElement& command)

		        System.Boolean boolean8 = .TryGetValue(local55, local58) //(TKey key, TValue& item)

		        System.Int32 length = byte2.Length

		        if (length <= 0)
                    goto INSN_181C29CD3
                endif

		        System.Int32 length2 = byte2.Length
		        System.Int32 local62 = length2 - 1
		          = length2.
		        byte2. = constant85
		          = length2.
		        byte2. = 
		          = length2.
		        byte2. = constant85
		          = length2.
		        byte2. = 
		          = length2.
		        byte2. = constant85
		          = length2.
		        byte2. = 
		          = length2.
		        byte2. = constant85
		        byte2. = 

		        if (length != 0)
                    goto INSN_181C29C60
                endif
		          = length2.
		        byte2.m_value = constant86
		          = length2.
		        byte2. = 
		        byte2. = constant86

		        INSN_181C29CD3:
		        ulong local64 = 0

		        if (length <= 0)
                    goto INSN_181C29D7F
                endif
		          = byte2.
		        length2. = constant87
		          = byte2.
		        length2. = local64
		          = byte2.
		        length2. = constant87
		          = byte2.
		        length2. = local64
		          = byte2.
		        length2. = constant87
		          = byte2.
		        length2. = local64
		          = byte2.
		        length2. = constant87
		        length2. = local64

		        if (length != 0)
                    goto INSN_181C29D00
                endif
		          = byte2.
		        length2.m_value = constant88
		          = byte2.
		        length2. = local64
		        length2. = constant88

		        INSN_181C29D7F:

		        if (length != 0)
                    goto INSN_181C29BE0
                endif
		    else

		        System.String string = System.String.Format("Input Packet Validation - Malformed packet {0} Expected {1}", uInt32, uInt32) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.DeserializeUserInputSystem/DeserializeUserInputJob
	System.Void HandlePacketForUser(System.Int32 chunkIndex, ProjectM.Network.ConnectedUser& connectedUser, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> networkStates, Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserDestroyedEntityBuffer> userDestroyedEntities, System.Int32 packetServerFrame)
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = .TryGetPacketContentAndConfirm(local7, local8, local8) //(PacketId packetId, NativeSlice`1& entitiesInPacket, NativeSlice`1& destroyedInPacket)

		if (boolean != False)

		    Unity.Collections.NativeSlice`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        ProjectM.Network.NetworkId current = .Current
		        System.Int32 local15 = current.Index

		        T item = .Item

		        if (constant43 != 0)

		            if (current == null)

		                if (current < constant25)
		                    System.Int32 local19 = current.Index

		                    networkStates.set_Item()

		                    System.Boolean boolean3 = .TryGetValue(current, local7) //(TKey key, TValue& item)

		                    if (boolean3 != False)

		                        ProjectM.Network.FrameChanged item2 = .Item

		                        System.Boolean boolean4 = .HasComponent(local7) //(Entity entity)

		                        if (boolean4 != False)

		                            T item3 = .Item

		                            .SetUserBit()

		                            .set_Item()
		                        endif
                                
		                        local7 += 1

		                        .Dispose()

		                        if (local7 != 0)
                                    goto INSN_181C2AB45
                                endif

		                        if (local7 == 0)
                                    goto INSN_181C2A967
                                endif
		                        System.Int32 -1 = 4294967295

		                        INSN_181C2A967:

		                        Unity.Collections.NativeSlice`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                        System.Boolean boolean5 = .MoveNext()

		                        if (boolean5 == False)
                                    goto INSN_181C2AB05
                                endif

		                        Unity.Entities.Entity current2 = .Current

		                        System.Boolean boolean6 = .HasComponent(current2) //(Entity entity)

		                        if (boolean6 == False)
                                    goto INSN_181C2A9A1
                                endif

		                        T item4 = .Item
		                          = .
		                        ulong local34 = 0

		                        System.Int32 length = .Length

		                        if (local34 >= length)
                                    goto INSN_181C2AA7B
                                endif

		                        ProjectM.Network.UserDestroyedEntityBuffer item5 = .Item

		                        [instruction error - managed method being called is null]

		                        if (item5 != 0)
                                    goto INSN_181C2AA6A
                                endif
		                        local34 += 1

		                        INSN_181C2AA6A:

		                        .RemoveAt(local34) //(Int32 index)

		                        INSN_181C2AA7B:

		                        .RemoveUserBit(local34) //(Int32 userIndex)

		                        System.Boolean isEmpty = .IsEmpty

		                        if (isEmpty != False)
                                    goto INSN_181C2AAE7
                                endif

		                        .set_Item()

		                        INSN_181C2AAE7:

		                        .DestroyEntity()

		                        INSN_181C2AB05:

		                        .Dispose()

		                        if (local7 != 0)
                                    goto INSN_181C2AB50
                                endif
		                    endif
                            
		                    return

		                    INSN_181C2AB45:

		                    INSN_181C2AB50:


