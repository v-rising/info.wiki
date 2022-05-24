Type: Snapshot_fekcijijf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fekcijijf
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>& buffer_AbilityStateBuffer)
		ulong local6 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        if (constant31 > 255)
		            System.Object[] local18 = new System.Object[4]

		            if (local18 != 0)

		                if (local18 == 0)
                            goto INSN_184DB8824
                        endif
		            endif
                    
		            local18[0] = local18

		            if (constant42 == 0)
                        goto INSN_184DB82FF
                    endif

		            if (constant42 == 0)
                        goto INSN_184DB8844
                    endif

		            INSN_184DB82FF:
		            local18[1] = constant42

		            if (constant42 == 0)
                        goto INSN_184DB834B
                    endif

		            if (constant42 == 0)
                        goto INSN_184DB8864
                    endif

		            INSN_184DB834B:
		            local18[2] = constant42

		            if (constant42 == 0)
                        goto INSN_184DB839B
                    endif

		            if (constant42 == 0)
                        goto INSN_184DB8884
                    endif

		            INSN_184DB839B:
		            local18[3] = constant42

		            System.String string = System.String.Format("Synced Integer '(int)AbilityGroupComboState_ComboIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        ulong local23 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local23, 255, 255) //(Int32 min, Int32 max, Int32 value)
		    endif
            

		    if (item == 0)
                goto INSN_184DB86BC
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184DB84D1
            endif
		    ProjectM.Network.NetworkId abilityGroupState_Character = this.AbilityGroupState_Character

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupState_Character) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184DB84D1:

		    if (item == 0)
                goto INSN_184DB84E5
            endif

		    netBuffer.Write()

		    INSN_184DB84E5:

		    if (item == 0)
                goto INSN_184DB86BC
            endif
		    System.Int32 abilityGroupState_SlotIndex = this.AbilityGroupState_SlotIndex

		    if (abilityGroupState_SlotIndex <= 127)
                goto INSN_184DB869D
            endif
		    System.Object[] local38 = new System.Object[4]

		    if (local38 == 0)
                goto INSN_184DB8559
            endif

		    if (local38 == 0)
                goto INSN_184DB88A4
            endif

		    INSN_184DB8559:
		    local38[0] = local38
		    System.Int32 abilityGroupState_SlotIndex2 = this.AbilityGroupState_SlotIndex

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_184DB85A8
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_184DB88CA
            endif

		    INSN_184DB85A8:
		    local38[1] = abilityGroupState_SlotIndex2

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_184DB85F4
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_184DB88EA
            endif

		    INSN_184DB85F4:
		    local38[2] = abilityGroupState_SlotIndex2

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_184DB8641
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_184DB890A
            endif

		    INSN_184DB8641:
		    local38[3] = abilityGroupState_SlotIndex2

		    System.String string2 = System.String.Format("Synced Integer '(int)AbilityGroupState_SlotIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 abilityGroupState_SlotIndex3 = this.AbilityGroupState_SlotIndex

		    INSN_184DB869D:
		    ulong local45 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local45, 127, 127) //(Int32 min, Int32 max, Int32 value)

		    INSN_184DB86BC:

		    if ( == local6)
                goto INSN_184DB878B
            endif

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = netBuffer.Length

		    if (length2 <= 0)
                goto INSN_184DB878B
            endif

		    ProjectM.Network.Snapshot_AbilityStateBuffer item2 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local6 += 1

		    System.Int32 length3 = .Length

		    INSN_184DB878B:

		    if ( == 0)
                goto INSN_184DB87FD
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184DB87FD
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184DB87FD:
		    return
		    throw new System.NullReferenceException()

		    INSN_184DB8824:

		    INSN_184DB8844:

		    INSN_184DB8864:

		    INSN_184DB8884:

		    INSN_184DB88A4:

		    INSN_184DB88CA:

		    INSN_184DB88EA:

		    INSN_184DB890A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fekcijijf
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer> buffer_AbilityStateBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local15 = 0

		        System.Int32 int32 = netBuffer.ReadRangedInteger(local15, 255) //(Int32 min, Int32 max)
		        this.AbilityGroupComboState_ComboIndex = int32
		    endif
            

		    if (local4 == 0)
                goto INSN_184DB7F07
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184DB7EDA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityGroupState_Character = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DB7EDA:

		    if (boolean3 == False)
                goto INSN_184DB7EED
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()
		    this.AbilityGroupState_GroupId = int322

		    INSN_184DB7EED:

		    if (boolean4 == False)
                goto INSN_184DB7F07
            endif
		    ulong local31 = 0
		    System.Int32 127 = 127

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local31, 127) //(Int32 min, Int32 max)
		    this.AbilityGroupState_SlotIndex = int323

		    INSN_184DB7F07:

		    if (local4 == 0)
                goto INSN_184DB7FE9
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local38 = 0

		    if (int324 <= 0)
                goto INSN_184DB7FE9
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int325 = .Add(networkId2) //(T elem)
		    local38 += 1

		    INSN_184DB7FE9:

		    if ( == 0)
                goto INSN_184DB804E
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184DB804E
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_184DB804E:
		    return


