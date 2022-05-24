Type: Snapshot_adbkeikkjje


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbkeikkjje
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>& buffer_AbilityStateBuffer)
		ulong local6 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        ulong local21 = 0

		        if (local21 <= constant38)
		        endif
                
		        System.Object[] local22 = new System.Object[4]

		        if (local22 == 0)
                    goto INSN_1835E1AC5
                endif

		        if (local22 == 0)
                    goto INSN_1835E247F
                endif

		        INSN_1835E1AC5:
		        local22[0] = local22

		        if (local22 == 0)
                    goto INSN_1835E1B16
                endif

		        if (local22 == 0)
                    goto INSN_1835E249F
                endif

		        INSN_1835E1B16:
		        local22[1] = local22

		        if (local22 == 0)
                    goto INSN_1835E1B62
                endif

		        if (local22 == 0)
                    goto INSN_1835E24BF
                endif

		        INSN_1835E1B62:
		        local22[2] = local22

		        if (local22 == 0)
                    goto INSN_1835E1BB2
                endif

		        if (local22 == 0)
                    goto INSN_1835E24DF
                endif

		        INSN_1835E1BB2:
		        local22[3] = local22

		        System.String string = System.String.Format("Synced Float '(float)AbilityChargesState_ChargeTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local22) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1835E1C24
                endif

		        INSN_1835E1C24:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1835E1C3B
                endif

		        if (local21 <= 500)
                    goto INSN_1835E1C3E
                endif

		        INSN_1835E1C3B:
		        ulong local29 = 0

		        INSN_1835E1C3E:
		        ulong local30 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local29, local30, 500, local31) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1835E1E51
            endif
		    System.Int32 abilityChargesState_CurrentCharges = this.AbilityChargesState_CurrentCharges

		    if (abilityChargesState_CurrentCharges <= 255)
                goto INSN_1835E1E32
            endif
		    System.Object[] local33 = new System.Object[4]

		    if (local33 == 0)
                goto INSN_1835E1CE6
            endif

		    if (local33 == 0)
                goto INSN_1835E24FF
            endif

		    INSN_1835E1CE6:
		    local33[0] = local33
		    System.Int32 abilityChargesState_CurrentCharges2 = this.AbilityChargesState_CurrentCharges

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1835E1D34
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1835E2525
            endif

		    INSN_1835E1D34:
		    local33[1] = abilityChargesState_CurrentCharges2

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1835E1D80
            endif

		    if (abilityChargesState_CurrentCharges2 == 0)
                goto INSN_1835E2545
            endif

		    INSN_1835E1D80:
		    local33[2] = abilityChargesState_CurrentCharges2

		    if (255 == 0)
                goto INSN_1835E1DD1
            endif

		    if (255 == 0)
                goto INSN_1835E2565
            endif

		    INSN_1835E1DD1:
		    local33[3] = 255

		    System.String string2 = System.String.Format("Synced Integer '(int)AbilityChargesState_CurrentCharges' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Int32 abilityChargesState_CurrentCharges3 = this.AbilityChargesState_CurrentCharges

		    INSN_1835E1E32:
		    ulong local40 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local40, 255, 255) //(Int32 min, Int32 max, Int32 value)

		    INSN_1835E1E51:
		endif
        
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1835E2058
        endif
		System.Int32 abilityGroupComboState_ComboIndex = this.AbilityGroupComboState_ComboIndex

		if (abilityGroupComboState_ComboIndex <= 255)
            goto INSN_1835E2039
        endif
		System.Object[] local45 = new System.Object[4]

		if (local45 == 0)
            goto INSN_1835E1EED
        endif

		if (local45 == 0)
            goto INSN_1835E2585
        endif

		INSN_1835E1EED:
		local45[0] = local45
		System.Int32 abilityGroupComboState_ComboIndex2 = this.AbilityGroupComboState_ComboIndex

		if (abilityGroupComboState_ComboIndex2 == 0)
            goto INSN_1835E1F3B
        endif

		if (abilityGroupComboState_ComboIndex2 == 0)
            goto INSN_1835E25AB
        endif

		INSN_1835E1F3B:
		local45[1] = abilityGroupComboState_ComboIndex2

		if (abilityGroupComboState_ComboIndex2 == 0)
            goto INSN_1835E1F87
        endif

		if (abilityGroupComboState_ComboIndex2 == 0)
            goto INSN_1835E25CB
        endif

		INSN_1835E1F87:
		local45[2] = abilityGroupComboState_ComboIndex2

		if (255 == 0)
            goto INSN_1835E1FD8
        endif

		if (255 == 0)
            goto INSN_1835E25EB
        endif

		INSN_1835E1FD8:
		local45[3] = 255

		System.String string3 = System.String.Format("Synced Integer '(int)AbilityGroupComboState_ComboIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Int32 abilityGroupComboState_ComboIndex3 = this.AbilityGroupComboState_ComboIndex

		INSN_1835E2039:
		ulong local52 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local52, 255, 255) //(Int32 min, Int32 max, Int32 value)

		INSN_1835E2058:

		if (item == 0)
            goto INSN_1835E22F9
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(int322) //(Boolean value)

		netBuffer.Write(int322) //(Boolean value)

		netBuffer.Write(int322) //(Boolean value)

		if (int322 == 0)
            goto INSN_1835E2112
        endif
		ProjectM.Network.NetworkId abilityGroupState_Character = this.AbilityGroupState_Character

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupState_Character) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1835E2112:

		if (int322 == 0)
            goto INSN_1835E2125
        endif

		netBuffer.Write()

		INSN_1835E2125:

		if (int322 == 0)
            goto INSN_1835E22F9
        endif
		System.Int32 abilityGroupState_SlotIndex = this.AbilityGroupState_SlotIndex

		if (abilityGroupState_SlotIndex <= 127)
            goto INSN_1835E22DA
        endif
		System.Object[] local67 = new System.Object[4]

		if (local67 == 0)
            goto INSN_1835E2198
        endif

		if (local67 == 0)
            goto INSN_1835E260B
        endif

		INSN_1835E2198:
		local67[0] = local67
		System.Int32 abilityGroupState_SlotIndex2 = this.AbilityGroupState_SlotIndex

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1835E21E6
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1835E2631
        endif

		INSN_1835E21E6:
		local67[1] = abilityGroupState_SlotIndex2

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1835E2232
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1835E2651
        endif

		INSN_1835E2232:
		local67[2] = abilityGroupState_SlotIndex2

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1835E227F
        endif

		if (abilityGroupState_SlotIndex2 == 0)
            goto INSN_1835E2671
        endif

		INSN_1835E227F:
		local67[3] = abilityGroupState_SlotIndex2

		System.String string4 = System.String.Format("Synced Integer '(int)AbilityGroupState_SlotIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local67) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Int32 abilityGroupState_SlotIndex3 = this.AbilityGroupState_SlotIndex

		INSN_1835E22DA:
		ulong local74 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local74, 127, 127) //(Int32 min, Int32 max, Int32 value)

		INSN_1835E22F9:

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835E23CD
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local6 += 1

		System.Int32 length3 = .Length

		INSN_1835E23CD:
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1835E243F
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1835E243F:
		return
		throw new System.NullReferenceException()

		INSN_1835E247F:

		INSN_1835E249F:

		INSN_1835E24BF:

		INSN_1835E24DF:

		INSN_1835E24FF:

		INSN_1835E2525:

		INSN_1835E2545:

		INSN_1835E2565:

		INSN_1835E2585:

		INSN_1835E25AB:

		INSN_1835E25CB:

		INSN_1835E25EB:

		INSN_1835E260B:

		INSN_1835E2631:

		INSN_1835E2651:

		INSN_1835E2671:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbkeikkjje
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer> buffer_AbilityStateBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local17 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local17, 500, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbilityChargesState_ChargeTime = single
		    endif
            

		    if (boolean2 == False)
                goto INSN_1835E15A3
            endif
		    ulong local21 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local21, 255) //(Int32 min, Int32 max)
		    this.AbilityChargesState_CurrentCharges = int32
		endif
        

		if (local4 == 0)
            goto INSN_1835E15CD
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_1835E15CD
        endif
		ulong local26 = 0

		System.Int32 int322 = netBuffer.ReadRangedInteger(local26, 255) //(Int32 min, Int32 max)
		this.AbilityGroupComboState_ComboIndex = int322

		INSN_1835E15CD:

		if (local4 == 0)
            goto INSN_1835E1692
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1835E1665
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AbilityGroupState_Character = networkId

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835E1665:

		if (boolean5 == False)
            goto INSN_1835E1678
        endif

		System.Int32 int323 = netBuffer.ReadInt32()
		this.AbilityGroupState_GroupId = int323

		INSN_1835E1678:

		if (boolean6 == False)
            goto INSN_1835E1692
        endif
		ulong local42 = 0
		System.Int32 127 = 127

		System.Int32 int324 = netBuffer.ReadRangedInteger(local42, 127) //(Int32 min, Int32 max)
		this.AbilityGroupState_SlotIndex = int324

		INSN_1835E1692:

		if ( == 0)
            goto INSN_1835E1779
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local49 = 0

		if (int325 <= 0)
            goto INSN_1835E1779
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int326 = .Add(networkId2) //(T elem)
		local49 += 1

		INSN_1835E1779:

		if ( == 0)
            goto INSN_1835E17DB
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1835E17DB
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1835E17DB:
		return


