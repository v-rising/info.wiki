Type: Snapshot_ijebfjkkg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ijebfjkkg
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

		        if (local15 <= constant31)
		        endif
                
		        System.Object[] local18 = new System.Object[4]

		        if (local18 == 0)
                    goto INSN_183C9653C
                endif

		        if (local18 == 0)
                    goto INSN_183C96C91
                endif

		        INSN_183C9653C:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_183C9658E
                endif

		        if (local18 == 0)
                    goto INSN_183C96CB1
                endif

		        INSN_183C9658E:
		        local18[1] = local18

		        if (local18 == 0)
                    goto INSN_183C965DE
                endif

		        if (local18 == 0)
                    goto INSN_183C96CD1
                endif

		        INSN_183C965DE:
		        local18[2] = local18

		        if (local18 == 0)
                    goto INSN_183C9662E
                endif

		        if (local18 == 0)
                    goto INSN_183C96CF1
                endif

		        INSN_183C9662E:
		        local18[3] = local18

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183C9669C
                endif

		        INSN_183C9669C:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183C966B3
                endif

		        if (local15 <= 10)
                    goto INSN_183C966B6
                endif

		        INSN_183C966B3:
		        ulong local25 = 0

		        INSN_183C966B6:
		        ulong local27 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local25, local27, 10, local28) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_183C96957
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183C96957
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local15 > abilityCooldownData_MaxCooldown)
                goto INSN_183C96746
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_183C968E8
            endif

		    INSN_183C96746:
		    System.Object[] local32 = new System.Object[4]

		    if (local32 == 0)
                goto INSN_183C9679A
            endif

		    if (local32 == 0)
                goto INSN_183C96D11
            endif

		    INSN_183C9679A:
		    local32[0] = local32

		    if (local32 == 0)
                goto INSN_183C967ED
            endif

		    if (local32 == 0)
                goto INSN_183C96D37
            endif

		    INSN_183C967ED:
		    local32[1] = local32

		    if (local32 == 0)
                goto INSN_183C9683D
            endif

		    if (local32 == 0)
                goto INSN_183C96D57
            endif

		    INSN_183C9683D:
		    local32[2] = local32

		    if (local32 == 0)
                goto INSN_183C9688D
            endif

		    if (local32 == 0)
                goto INSN_183C96D77
            endif

		    INSN_183C9688D:
		    local32[3] = local32

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_183C968E8:
		    local34 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C968FC
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_183C96900
            endif

		    INSN_183C968FC:

		    INSN_183C96900:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C96913
            endif

		    if (local15 <= 1800)
                goto INSN_183C96916
            endif

		    INSN_183C96913:
		    ulong local41 = 0

		    INSN_183C96916:
		    ulong local43 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local41, local43, 1800, local44) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C96957:

		    if (item == 0)
                goto INSN_183C96BE5
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_183C969B7
            endif

		    netBuffer.Write(local41) //(Double source)

		    INSN_183C969B7:

		    if (string2 == 0)
                goto INSN_183C96BE5
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local15 > abilityCooldownState_CurrentCooldown)
                goto INSN_183C969D4
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_183C96B76
            endif

		    INSN_183C969D4:
		    System.Object[] local51 = new System.Object[4]

		    if (local51 == 0)
                goto INSN_183C96A28
            endif

		    if (local51 == 0)
                goto INSN_183C96D97
            endif

		    INSN_183C96A28:
		    local51[0] = local51

		    if (local51 == 0)
                goto INSN_183C96A7B
            endif

		    if (local51 == 0)
                goto INSN_183C96DBD
            endif

		    INSN_183C96A7B:
		    local51[1] = local51

		    if (local51 == 0)
                goto INSN_183C96ACB
            endif

		    if (local51 == 0)
                goto INSN_183C96DDD
            endif

		    INSN_183C96ACB:
		    local51[2] = local51

		    if (local51 == 0)
                goto INSN_183C96B1B
            endif

		    if (local51 == 0)
                goto INSN_183C96DFD
            endif

		    INSN_183C96B1B:
		    local51[3] = local51

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local51) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_183C96B76:
		    local53 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183C96B8A
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_183C96B8E
            endif

		    INSN_183C96B8A:

		    INSN_183C96B8E:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183C96BA1
            endif

		    if (local15 <= 1800)
                goto INSN_183C96BA4
            endif

		    INSN_183C96BA1:
		    ulong local60 = 0

		    INSN_183C96BA4:
		    ulong local62 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local60, local62, 1800, local63) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C96BE5:
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_183C96C57
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183C96C57:
		    return
		    throw new System.NullReferenceException()

		    INSN_183C96C91:

		    INSN_183C96CB1:

		    INSN_183C96CD1:

		    INSN_183C96CF1:

		    INSN_183C96D11:

		    INSN_183C96D37:

		    INSN_183C96D57:

		    INSN_183C96D77:

		    INSN_183C96D97:

		    INSN_183C96DBD:

		    INSN_183C96DDD:

		    INSN_183C96DFD:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ijebfjkkg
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

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local13, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbilityCastTimeData_MaxCastTime = single
		    endif
            

		    if (local3 == 0)
                goto INSN_183C961D9
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183C961D9
            endif
		    ulong local17 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local17, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_183C961D9:

		    if (local3 == 0)
                goto INSN_183C96251
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183C9620B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183C9620B:

		    if (boolean4 == False)
                goto INSN_183C96251
            endif
		    ulong local25 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local25, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_183C96251:

		    if (local3 == 0)
                goto INSN_183C962BB
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_183C962BB
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C962BB:
		    return


