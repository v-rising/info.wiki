Type: SerializeUserInputJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/SerializeUserInputJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Collections.NativeArray`1<ProjectM.Network.ClientNetworkState> nativeArray = .GetNativeArray<ProjectM.Network.ClientNetworkState>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.ReceivedServerFrame> receivedServerFrameType = this.ReceivedServerFrameType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.ReceivedServerFrame> bufferAccessor = .GetBufferAccessor<ProjectM.Network.ReceivedServerFrame>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.OutgoingNetBuffer> outgoingNetBufferType = this.OutgoingNetBufferType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.OutgoingNetBuffer> bufferAccessor2 = .GetBufferAccessor<ProjectM.Network.OutgoingNetBuffer>()
		ulong local12 = 0
		ulong local13 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = chunk.Item

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = chunk.Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray2 = chunk.AsNativeArray()

		    Unity.Collections.NativeArray`1<T> nativeArray3 = chunk.AsNativeArray()

		    this.SerializeUserInput()
		    local7. = local15
		    local12 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SerializeAndSendUserInputSystem/SerializeUserInputJob
	System.Void SerializeUserInput(ProjectM.Network.ClientNetworkState& networkState, Unity.Collections.NativeArray`1<ProjectM.Network.ReceivedServerFrame> receivedServerFrames, Unity.Collections.NativeArray`1<System.Byte> dstBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 304
		ulong local7 = 0
		System.Int64 local8 = 304
		ulong local9 = 0
		ulong local10 = 0
		networkState.BufferPositionBits = local9
		ulong local11 = 0

		..ctor(local7, local11) //(NativeArray`1 buffer, Int32 bitsOffset)
		ulong local12 = 0
		ulong local13 = 0

		.Write(local13) //(Byte source)
		ulong local14 = 0
		ulong local15 = 0

		[instruction error - managed method being called is null]
		System.Int32 local16 = this.CurrentFrame
		ulong local17 = 0

		[instruction error - managed method being called is null]
		System.Int32 local18 = receivedServerFrames.m_Length
		ulong local19 = 0

		.Write(local18) //(Byte source)
		System.Int32 local20 = receivedServerFrames.m_Length

		if (local20 > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    if (local20 == 0)
		    endif
            
		    System.Boolean local22 = this.HasLocalCharacter
		    ulong local23 = 0

		    .Write(local22) //(Boolean value)
		    System.Boolean local24 = this.IsInSafeSpace
		    ulong local25 = 0

		    .Write(local24) //(Boolean value)
		    ulong local26 = 0

		    .WritePadBits()

		    if (this.HasLocalCharacter == False)
                goto INSN_181BECE38
            endif
		    System.Int32 local27 = this.AbilityBar.ClientCastStartedCounter
		    ulong local28 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local29 = this.AbilityBar.ClientInterruptCounter
		    ulong local30 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.AbilityBar_Client local31 = this.AbilityBar
		    ulong local32 = 0

		    ProjectM.Network.NetworkSync.WriteNetworkId()
		    ulong local33 = 0

		    [instruction error - managed method being called is null]
		    System.Boolean local34 = local9 == 0
		    ulong local35 = 0

		    .Write(local34) //(Boolean value)

		    if (local9 != 0)
                goto INSN_181BECE38
            endif
		    ProjectM.Network.NetworkId local36 = this.Interactor.TargetNetworkId
		    ulong local37 = 0

		    ProjectM.Network.NetworkSync.WriteNetworkId(local4, local36) //(NetBufferOut& netBuffer, NetworkId networkId)
		    ProjectM.PrefabGUID local38 = this.Interactor.InteractAbilityGuid
		    ulong local39 = 0

		    [instruction error - managed method being called is null]

		    INSN_181BECE38:
		    ulong local40 = 0
		    ulong local41 = 0
		    ulong local42 = 0

		    .Write(local41) //(Byte source)
		    System.Int32 local43 = this.InputCommands.m_Length

		    if (local43 <= 0)
                goto INSN_181BECF1A
            endif
		    Unity.Collections.NativeArray`1<ProjectM.Network.InputCommandBufferElement> local44 = this.InputCommands
		    System.Int64 local45 = local43 * 304


