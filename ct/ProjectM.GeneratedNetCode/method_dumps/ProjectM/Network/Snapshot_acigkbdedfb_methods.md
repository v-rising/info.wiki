Type: Snapshot_acigkbdedfb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acigkbdedfb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>& buffer_AbilityStateBuffer)
		ulong local6 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 3) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_1848BF6F6
            endif

		    netBuffer.Write()

		    INSN_1848BF6F6:

		    if (item == 0)
                goto INSN_1848BF8CD
            endif
		    System.Int32 abilityGroupState_SlotIndex = this.AbilityGroupState_SlotIndex

		    if (abilityGroupState_SlotIndex <= 127)
                goto INSN_1848BF8AE
            endif
		    System.Object[] local26 = new System.Object[4]

		    if (local26 == 0)
                goto INSN_1848BF76A
            endif

		    if (local26 == 0)
                goto INSN_1848BFA37
            endif

		    INSN_1848BF76A:
		    local26[0] = local26
		    System.Int32 abilityGroupState_SlotIndex2 = this.AbilityGroupState_SlotIndex

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1848BF7B9
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1848BFA57
            endif

		    INSN_1848BF7B9:
		    local26[1] = abilityGroupState_SlotIndex2

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1848BF805
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1848BFA77
            endif

		    INSN_1848BF805:
		    local26[2] = abilityGroupState_SlotIndex2

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1848BF852
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1848BFA97
            endif

		    INSN_1848BF852:
		    local26[3] = abilityGroupState_SlotIndex2

		    System.String string = System.String.Format("Synced Integer '(int)AbilityGroupState_SlotIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local26) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 abilityGroupState_SlotIndex3 = this.AbilityGroupState_SlotIndex

		    INSN_1848BF8AE:
		    ulong local33 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local33, 127, 127) //(Int32 min, Int32 max, Int32 value)
		endif
        

		if ( == local6)
            goto INSN_1848BF99B
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1848BF99B
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local6 += 1

		System.Int32 length3 = .Length

		INSN_1848BF99B:

		if ( == 0)
            goto INSN_1848BFA0D
        endif
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1848BFA0D
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1848BFA0D:
		return
		throw new System.NullReferenceException()

		INSN_1848BFA37:

		INSN_1848BFA57:

		INSN_1848BFA77:

		INSN_1848BFA97:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acigkbdedfb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer> buffer_AbilityStateBuffer)
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local5, 3) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.AbilityGroupState_Character = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (boolean2 == False)
                goto INSN_1848BF333
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityGroupState_GroupId = int32

		    INSN_1848BF333:

		    if (boolean3 == False)
                goto INSN_1848BF34D
            endif
		    ulong local25 = 0
		    System.Int32 127 = 127

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local25, 127) //(Int32 min, Int32 max)
		    this.AbilityGroupState_SlotIndex = int322
		endif
        

		if (local4 == 0)
            goto INSN_1848BF429
        endif

		System.Int32 int323 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityStateBuffer.Clear()
		ulong local32 = 0

		if (int323 <= 0)
            goto INSN_1848BF429
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int324 = .Add(networkId2) //(T elem)
		local32 += 1

		INSN_1848BF429:

		if ( == 0)
            goto INSN_1848BF48E
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1848BF48E
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1848BF48E:
		return


