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
                    goto INSN_182A30870
                endif

		        if (local21 == 0)
                    goto INSN_182A31020
                endif

		        INSN_182A30870:
		        local21[0] = local21

		        if (local21 == 0)
                    goto INSN_182A308C2
                endif

		        if (local21 == 0)
                    goto INSN_182A31040
                endif

		        INSN_182A308C2:
		        local21[1] = local21

		        if (local21 == 0)
                    goto INSN_182A3090E
                endif

		        if (local21 == 0)
                    goto INSN_182A31060
                endif

		        INSN_182A3090E:
		        local21[2] = local21

		        if (local21 == 0)
                    goto INSN_182A3095E
                endif

		        if (local21 == 0)
                    goto INSN_182A31080
                endif

		        INSN_182A3095E:
		        local21[3] = local21

		        System.String string = System.String.Format("Synced Float '(float)AbilityChargesState_ChargeTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local21) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_182A309CB
                endif

		        INSN_182A309CB:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_182A309E2
                endif

		        if (local20 <= 500)
                    goto INSN_182A309E5
                endif

		        INSN_182A309E2:
		        ulong local28 = 0

		        INSN_182A309E5:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local28, local29, 500, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_182A30BF7
            endif
		    System.Int32 abilityChargesState_CurrentCharges = this.AbilityChargesState_CurrentCharges

		    if (abilityChargesState_CurrentCharges <= 255)
                goto INSN_182A30BD8
            endif
		    System.Object[] local32 = new System.Object[4]

		    if (local32 == 0)
                goto INSN_182A30A94
            endif

		    if (local32 == 0)
                goto INSN_182A310A0
            endif

		    INSN_182A30A94:
		    local32[0] = local32
		    System.Int32 abilityChargesState_CurrentCharges2 = this.AbilityChargesState_CurrentCharges

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_182A30AE3
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_182A310C6
            endif

		    INSN_182A30AE3:
		    local32[1] = abilityChargesState_CurrentCharges2

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_182A30B2F
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_182A310E6
            endif

		    INSN_182A30B2F:
		    local32[2] = abilityChargesState_CurrentCharges2

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_182A30B7C
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_182A31106
            endif

		    INSN_182A30B7C:
		    local32[3] = abilityChargesState_CurrentCharges2

		    System.String string2 = System.String.Format("Synced Integer '(int)AbilityChargesState_CurrentCharges' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 abilityChargesState_CurrentCharges3 = this.AbilityChargesState_CurrentCharges

		    INSN_182A30BD8:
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
            goto INSN_182A30CB1
        endif
		ProjectM.Network.NetworkId abilityGroupState_Character = this.AbilityGroupState_Character

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupState_Character) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_182A30CB1:

		if (item == 0)
            goto INSN_182A30CC5
        endif

		netBuffer.Write()

		INSN_182A30CC5:

		if (item == 0)
            goto INSN_182A30E9C
        endif
		System.Int32 abilityGroupState_SlotIndex = this.AbilityGroupState_SlotIndex

		if (abilityGroupState_SlotIndex <= 127)
            goto INSN_182A30E7D
        endif
		System.Object[] local54 = new System.Object[4]

		if (local54 == 0)
            goto INSN_182A30D39
        endif

		if (local54 == 0)
            goto INSN_182A31126
        endif

		INSN_182A30D39:
		local54[0] = local54
		System.Int32 abilityGroupState_SlotIndex2 = this.AbilityGroupState_SlotIndex

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_182A30D88
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_182A3114C
        endif

		INSN_182A30D88:
		local54[1] = abilityGroupState_SlotIndex2

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_182A30DD4
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_182A3116C
        endif

		INSN_182A30DD4:
		local54[2] = abilityGroupState_SlotIndex2

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_182A30E21
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_182A3118C
        endif

		INSN_182A30E21:
		local54[3] = abilityGroupState_SlotIndex2

		System.String string3 = System.String.Format("Synced Integer '(int)AbilityGroupState_SlotIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local54) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Int32 abilityGroupState_SlotIndex3 = this.AbilityGroupState_SlotIndex

		INSN_182A30E7D:
		ulong local61 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local61, 127, 127) //(Int32 min, Int32 max, Int32 value)

		INSN_182A30E9C:

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182A30F6B
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local6 += 1

		System.Int32 length3 = .Length

		INSN_182A30F6B:
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_182A30FDD
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_182A30FDD:
		return
		throw new System.NullReferenceException()

		INSN_182A31020:

		INSN_182A31040:

		INSN_182A31060:

		INSN_182A31080:

		INSN_182A310A0:

		INSN_182A310C6:

		INSN_182A310E6:

		INSN_182A31106:

		INSN_182A31126:

		INSN_182A3114C:

		INSN_182A3116C:

		INSN_182A3118C:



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
                goto INSN_182A303A2
            endif
		    ulong local20 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local20, 255) //(Int32 min, Int32 max)
		    this.AbilityChargesState_CurrentCharges = int32
		endif
        

		if (local4 == 0)
            goto INSN_182A30467
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_182A30432
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AbilityGroupState_Character = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A30432:

		if (boolean4 == False)
            goto INSN_182A30445
        endif

		System.Int32 int322 = netBuffer.ReadInt32()
		this.AbilityGroupState_GroupId = int322

		INSN_182A30445:

		if (boolean5 == False)
            goto INSN_182A3045F
        endif
		ulong local36 = 0
		System.Int32 127 = 127

		System.Int32 int323 = netBuffer.ReadRangedInteger(local36, 127) //(Int32 min, Int32 max)
		this.AbilityGroupState_SlotIndex = int323

		INSN_182A3045F:

		INSN_182A30467:

		if (local4 == 0)
            goto INSN_182A3054C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local43 = 0

		if (int324 <= 0)
            goto INSN_182A3054C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local43 += 1

		INSN_182A3054C:

		if ( == 0)
            goto INSN_182A305B1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182A305B1
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		INSN_182A305B1:
		return


