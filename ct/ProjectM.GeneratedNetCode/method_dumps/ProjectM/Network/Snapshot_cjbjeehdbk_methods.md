Type: Snapshot_cjbjeehdbk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjbjeehdbk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>& buffer_AbilityStateBuffer)
		ulong local6 = 0
		System.Int32 10 = 10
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
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        ulong local20 = 0

		        if (local20 <= constant35)
		        endif
                
		        System.Object[] local21 = new System.Object[4]

		        if (local21 == 0)
                    goto INSN_184257F70
                endif

		        if (local21 == 0)
                    goto INSN_184258720
                endif

		        INSN_184257F70:
		        local21[0] = local21

		        if (local21 == 0)
                    goto INSN_184257FC2
                endif

		        if (local21 == 0)
                    goto INSN_184258740
                endif

		        INSN_184257FC2:
		        local21[1] = local21

		        if (local21 == 0)
                    goto INSN_18425800E
                endif

		        if (local21 == 0)
                    goto INSN_184258760
                endif

		        INSN_18425800E:
		        local21[2] = local21

		        if (local21 == 0)
                    goto INSN_18425805E
                endif

		        if (local21 == 0)
                    goto INSN_184258780
                endif

		        INSN_18425805E:
		        local21[3] = local21

		        System.String string = System.String.Format("Synced Float '(float)AbilityChargesState_ChargeTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local21) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1842580CB
                endif

		        INSN_1842580CB:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1842580E2
                endif

		        if (local20 <= 500)
                    goto INSN_1842580E5
                endif

		        INSN_1842580E2:
		        ulong local28 = 0

		        INSN_1842580E5:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local28, local29, 500, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1842582F7
            endif
		    System.Int32 abilityChargesState_CurrentCharges = this.AbilityChargesState_CurrentCharges

		    if (abilityChargesState_CurrentCharges <= 255)
                goto INSN_1842582D8
            endif
		    System.Object[] local32 = new System.Object[4]

		    if (local32 == 0)
                goto INSN_184258194
            endif

		    if (local32 == 0)
                goto INSN_1842587A0
            endif

		    INSN_184258194:
		    local32[0] = local32
		    System.Int32 abilityChargesState_CurrentCharges2 = this.AbilityChargesState_CurrentCharges

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1842581E3
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1842587C6
            endif

		    INSN_1842581E3:
		    local32[1] = abilityChargesState_CurrentCharges2

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_18425822F
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1842587E6
            endif

		    INSN_18425822F:
		    local32[2] = abilityChargesState_CurrentCharges2

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_18425827C
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_184258806
            endif

		    INSN_18425827C:
		    local32[3] = abilityChargesState_CurrentCharges2

		    System.String string2 = System.String.Format("Synced Integer '(int)AbilityChargesState_CurrentCharges' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 abilityChargesState_CurrentCharges3 = this.AbilityChargesState_CurrentCharges

		    INSN_1842582D8:
		    ulong local39 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local39, 255, 255) //(Int32 min, Int32 max, Int32 value)
		endif
        
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_1842583B1
        endif
		ProjectM.Network.NetworkId abilityGroupState_Character = this.AbilityGroupState_Character

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupState_Character) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1842583B1:

		if (item == 0)
            goto INSN_1842583C5
        endif

		netBuffer.Write()

		INSN_1842583C5:

		if (item == 0)
            goto INSN_18425859C
        endif
		System.Int32 abilityGroupState_SlotIndex = this.AbilityGroupState_SlotIndex

		if (abilityGroupState_SlotIndex <= 127)
            goto INSN_18425857D
        endif
		System.Object[] local54 = new System.Object[4]

		if (local54 == 0)
            goto INSN_184258439
        endif

		if (local54 == 0)
            goto INSN_184258826
        endif

		INSN_184258439:
		local54[0] = local54
		System.Int32 abilityGroupState_SlotIndex2 = this.AbilityGroupState_SlotIndex

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_184258488
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_18425884C
        endif

		INSN_184258488:
		local54[1] = abilityGroupState_SlotIndex2

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1842584D4
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_18425886C
        endif

		INSN_1842584D4:
		local54[2] = abilityGroupState_SlotIndex2

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_184258521
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_18425888C
        endif

		INSN_184258521:
		local54[3] = abilityGroupState_SlotIndex2

		System.String string3 = System.String.Format("Synced Integer '(int)AbilityGroupState_SlotIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local54) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Int32 abilityGroupState_SlotIndex3 = this.AbilityGroupState_SlotIndex

		INSN_18425857D:
		ulong local61 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local61, 127, 127) //(Int32 min, Int32 max, Int32 value)

		INSN_18425859C:

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18425866B
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local6 += 1

		System.Int32 length3 = .Length

		INSN_18425866B:
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1842586DD
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1842586DD:
		return
		throw new System.NullReferenceException()

		INSN_184258720:

		INSN_184258740:

		INSN_184258760:

		INSN_184258780:

		INSN_1842587A0:

		INSN_1842587C6:

		INSN_1842587E6:

		INSN_184258806:

		INSN_184258826:

		INSN_18425884C:

		INSN_18425886C:

		INSN_18425888C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjbjeehdbk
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

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local16 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local16, 500, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbilityChargesState_ChargeTime = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_184257AA2
            endif
		    ulong local20 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local20, 255) //(Int32 min, Int32 max)
		    this.AbilityChargesState_CurrentCharges = int32
		endif
        

		if (local4 == 0)
            goto INSN_184257B67
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_184257B32
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AbilityGroupState_Character = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184257B32:

		if (boolean4 == False)
            goto INSN_184257B45
        endif

		System.Int32 int322 = netBuffer.ReadInt32()
		this.AbilityGroupState_GroupId = int322

		INSN_184257B45:

		if (boolean5 == False)
            goto INSN_184257B5F
        endif
		ulong local36 = 0
		System.Int32 127 = 127

		System.Int32 int323 = netBuffer.ReadRangedInteger(local36, 127) //(Int32 min, Int32 max)
		this.AbilityGroupState_SlotIndex = int323

		INSN_184257B5F:

		INSN_184257B67:

		if (local4 == 0)
            goto INSN_184257C4C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local43 = 0

		if (int324 <= 0)
            goto INSN_184257C4C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local43 += 1

		INSN_184257C4C:

		if ( == 0)
            goto INSN_184257CB1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184257CB1
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		INSN_184257CB1:
		return


