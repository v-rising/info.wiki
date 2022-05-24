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
                    goto INSN_1820BFF7C
                endif

		        if (local18 == 0)
                    goto INSN_1820C06D1
                endif

		        INSN_1820BFF7C:
		        local18[0] = local18

		        if (local18 == 0)
                    goto INSN_1820BFFCE
                endif

		        if (local18 == 0)
                    goto INSN_1820C06F1
                endif

		        INSN_1820BFFCE:
		        local18[1] = local18

		        if (local18 == 0)
                    goto INSN_1820C001E
                endif

		        if (local18 == 0)
                    goto INSN_1820C0711
                endif

		        INSN_1820C001E:
		        local18[2] = local18

		        if (local18 == 0)
                    goto INSN_1820C006E
                endif

		        if (local18 == 0)
                    goto INSN_1820C0731
                endif

		        INSN_1820C006E:
		        local18[3] = local18

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local18) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1820C00DC
                endif

		        INSN_1820C00DC:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1820C00F3
                endif

		        if (local15 <= 10)
                    goto INSN_1820C00F6
                endif

		        INSN_1820C00F3:
		        ulong local25 = 0

		        INSN_1820C00F6:
		        ulong local27 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local25, local27, 10, local28) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1820C0397
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1820C0397
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local15 > abilityCooldownData_MaxCooldown)
                goto INSN_1820C0186
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_1820C0328
            endif

		    INSN_1820C0186:
		    System.Object[] local32 = new System.Object[4]

		    if (local32 == 0)
                goto INSN_1820C01DA
            endif

		    if (local32 == 0)
                goto INSN_1820C0751
            endif

		    INSN_1820C01DA:
		    local32[0] = local32

		    if (local32 == 0)
                goto INSN_1820C022D
            endif

		    if (local32 == 0)
                goto INSN_1820C0777
            endif

		    INSN_1820C022D:
		    local32[1] = local32

		    if (local32 == 0)
                goto INSN_1820C027D
            endif

		    if (local32 == 0)
                goto INSN_1820C0797
            endif

		    INSN_1820C027D:
		    local32[2] = local32

		    if (local32 == 0)
                goto INSN_1820C02CD
            endif

		    if (local32 == 0)
                goto INSN_1820C07B7
            endif

		    INSN_1820C02CD:
		    local32[3] = local32

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_1820C0328:
		    local34 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820C033C
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_1820C0340
            endif

		    INSN_1820C033C:

		    INSN_1820C0340:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820C0353
            endif

		    if (local15 <= 1800)
                goto INSN_1820C0356
            endif

		    INSN_1820C0353:
		    ulong local41 = 0

		    INSN_1820C0356:
		    ulong local43 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local41, local43, 1800, local44) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820C0397:

		    if (item == 0)
                goto INSN_1820C0625
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_1820C03F7
            endif

		    netBuffer.Write(local41) //(Double source)

		    INSN_1820C03F7:

		    if (string2 == 0)
                goto INSN_1820C0625
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local15 > abilityCooldownState_CurrentCooldown)
                goto INSN_1820C0414
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_1820C05B6
            endif

		    INSN_1820C0414:
		    System.Object[] local51 = new System.Object[4]

		    if (local51 == 0)
                goto INSN_1820C0468
            endif

		    if (local51 == 0)
                goto INSN_1820C07D7
            endif

		    INSN_1820C0468:
		    local51[0] = local51

		    if (local51 == 0)
                goto INSN_1820C04BB
            endif

		    if (local51 == 0)
                goto INSN_1820C07FD
            endif

		    INSN_1820C04BB:
		    local51[1] = local51

		    if (local51 == 0)
                goto INSN_1820C050B
            endif

		    if (local51 == 0)
                goto INSN_1820C081D
            endif

		    INSN_1820C050B:
		    local51[2] = local51

		    if (local51 == 0)
                goto INSN_1820C055B
            endif

		    if (local51 == 0)
                goto INSN_1820C083D
            endif

		    INSN_1820C055B:
		    local51[3] = local51

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local51) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_1820C05B6:
		    local53 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1820C05CA
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_1820C05CE
            endif

		    INSN_1820C05CA:

		    INSN_1820C05CE:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1820C05E1
            endif

		    if (local15 <= 1800)
                goto INSN_1820C05E4
            endif

		    INSN_1820C05E1:
		    ulong local60 = 0

		    INSN_1820C05E4:
		    ulong local62 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local60, local62, 1800, local63) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820C0625:
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_1820C0697
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1820C0697:
		    return
		    throw new System.NullReferenceException()

		    INSN_1820C06D1:

		    INSN_1820C06F1:

		    INSN_1820C0711:

		    INSN_1820C0731:

		    INSN_1820C0751:

		    INSN_1820C0777:

		    INSN_1820C0797:

		    INSN_1820C07B7:

		    INSN_1820C07D7:

		    INSN_1820C07FD:

		    INSN_1820C081D:

		    INSN_1820C083D:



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
                goto INSN_1820BFC19
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1820BFC19
            endif
		    ulong local17 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local17, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_1820BFC19:

		    if (local3 == 0)
                goto INSN_1820BFC91
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1820BFC4B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1820BFC4B:

		    if (boolean4 == False)
                goto INSN_1820BFC91
            endif
		    ulong local25 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local25, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_1820BFC91:

		    if (local3 == 0)
                goto INSN_1820BFCFB
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1820BFCFB
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820BFCFB:
		    return


