Type: Snapshot_adccijgghib


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adccijgghib
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		ulong local15 = 0

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        if (local15 <= constant32)
		        endif
                
		        System.Object[] local18 = new System.Object[4]

		        if (local18 == 0)
                    goto INSN_184D7E3C7
                endif

		        if (local18 == 0)
                    goto INSN_184D7E929
                endif

		        INSN_184D7E3C7:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_184D7E419
                endif

		        if (local18 == 0)
                    goto INSN_184D7E949
                endif

		        INSN_184D7E419:
		        local18[1] = local18

		        if (local18 == 0)
                    goto INSN_184D7E469
                endif

		        if (local18 == 0)
                    goto INSN_184D7E969
                endif

		        INSN_184D7E469:
		        local18[2] = local18

		        if (local18 == 0)
                    goto INSN_184D7E4B9
                endif

		        if (local18 == 0)
                    goto INSN_184D7E989
                endif

		        INSN_184D7E4B9:
		        local18[3] = local18

		        System.String string = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184D7E526
                endif

		        INSN_184D7E526:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184D7E53D
                endif

		        if (local15 <= 1800)
                    goto INSN_184D7E540
                endif

		        INSN_184D7E53D:
		        ulong local25 = 0

		        INSN_184D7E540:
		        ulong local27 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local25, local27, 1800, local28) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184D7E80D
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184D7E5E1
            endif

		    netBuffer.Write()

		    INSN_184D7E5E1:

		    if (item == 0)
                goto INSN_184D7E80D
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local15 > abilityCooldownState_CurrentCooldown)
                goto INSN_184D7E5FE
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_184D7E7A0
            endif

		    INSN_184D7E5FE:
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_184D7E652
            endif

		    if (local35 == 0)
                goto INSN_184D7E9A9
            endif

		    INSN_184D7E652:
		    local35[0] = local35

		    if (local35 == 0)
                goto INSN_184D7E6A5
            endif

		    if (local35 == 0)
                goto INSN_184D7E9CF
            endif

		    INSN_184D7E6A5:
		    local35[1] = local35

		    if (local35 == 0)
                goto INSN_184D7E6F5
            endif

		    if (local35 == 0)
                goto INSN_184D7E9EF
            endif

		    INSN_184D7E6F5:
		    local35[2] = local35

		    if (local35 == 0)
                goto INSN_184D7E745
            endif

		    if (local35 == 0)
                goto INSN_184D7EA0F
            endif

		    INSN_184D7E745:
		    local35[3] = local35

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_184D7E7A0:
		    local37 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D7E7B3
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_184D7E7B6
            endif

		    INSN_184D7E7B3:

		    INSN_184D7E7B6:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D7E7CA
            endif

		    if (local15 <= 1800)
                goto INSN_184D7E7CD
            endif

		    INSN_184D7E7CA:
		    ulong local44 = 0

		    INSN_184D7E7CD:
		    ulong local46 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local44, local46, 1800, local47) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D7E80D:

		    if (item == 0)
                goto INSN_184D7E87E
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_184D7E87E
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D7E87E:
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184D7E8F0
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184D7E8F0:
		    return
		    throw new System.NullReferenceException()

		    INSN_184D7E929:

		    INSN_184D7E949:

		    INSN_184D7E969:

		    INSN_184D7E989:

		    INSN_184D7E9A9:

		    INSN_184D7E9CF:

		    INSN_184D7E9EF:

		    INSN_184D7EA0F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adccijgghib
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local13 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local13, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbilityCooldownData_MaxCooldown = single
		    endif
            

		    if (local3 == 0)
                goto INSN_184D7E09E
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184D7E058
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184D7E058:

		    if (boolean3 == False)
                goto INSN_184D7E09E
            endif
		    ulong local21 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local21, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single2

		    INSN_184D7E09E:

		    if (local3 == 0)
                goto INSN_184D7E108
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184D7E108
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D7E108:

		    if (local3 == 0)
                goto INSN_184D7E147
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184D7E147
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_184D7E147:
		    return


