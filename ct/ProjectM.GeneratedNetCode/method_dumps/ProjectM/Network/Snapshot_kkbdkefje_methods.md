Type: Snapshot_kkbdkefje


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kkbdkefje
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		ulong local17 = 0

		if (item != 0)
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        if (local17 <= constant33)
		        endif
                
		        System.Object[] local20 = new System.Object[4]

		        if (local20 == 0)
                    goto INSN_181EDB133
                endif

		        if (local20 == 0)
                    goto INSN_181EDB96D
                endif

		        INSN_181EDB133:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_181EDB185
                endif

		        if (local20 == 0)
                    goto INSN_181EDB98D
                endif

		        INSN_181EDB185:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_181EDB1D5
                endif

		        if (local20 == 0)
                    goto INSN_181EDB9AD
                endif

		        INSN_181EDB1D5:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_181EDB225
                endif

		        if (local20 == 0)
                    goto INSN_181EDB9CD
                endif

		        INSN_181EDB225:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_181EDB293
                endif

		        INSN_181EDB293:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_181EDB2AA
                endif

		        if (local17 <= 10)
                    goto INSN_181EDB2AD
                endif

		        INSN_181EDB2AA:
		        ulong local27 = 0

		        INSN_181EDB2AD:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_181EDB54E
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_181EDB54E
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local17 > abilityCooldownData_MaxCooldown)
                goto INSN_181EDB33D
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_181EDB4DF
            endif

		    INSN_181EDB33D:
		    System.Object[] local34 = new System.Object[4]

		    if (local34 == 0)
                goto INSN_181EDB391
            endif

		    if (local34 == 0)
                goto INSN_181EDB9ED
            endif

		    INSN_181EDB391:
		    local34[0] = local34

		    if (local34 == 0)
                goto INSN_181EDB3E4
            endif

		    if (local34 == 0)
                goto INSN_181EDBA13
            endif

		    INSN_181EDB3E4:
		    local34[1] = local34

		    if (local34 == 0)
                goto INSN_181EDB434
            endif

		    if (local34 == 0)
                goto INSN_181EDBA33
            endif

		    INSN_181EDB434:
		    local34[2] = local34

		    if (local34 == 0)
                goto INSN_181EDB484
            endif

		    if (local34 == 0)
                goto INSN_181EDBA53
            endif

		    INSN_181EDB484:
		    local34[3] = local34

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_181EDB4DF:
		    local36 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_181EDB4F3
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_181EDB4F7
            endif

		    INSN_181EDB4F3:

		    INSN_181EDB4F7:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_181EDB50A
            endif

		    if (local17 <= 1800)
                goto INSN_181EDB50D
            endif

		    INSN_181EDB50A:
		    ulong local43 = 0

		    INSN_181EDB50D:
		    ulong local45 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local43, local45, 1800, local46) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_181EDB54E:

		    if (item == 0)
                goto INSN_181EDB7DD
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_181EDB5AF
            endif

		    netBuffer.Write(local43) //(Double source)

		    INSN_181EDB5AF:

		    if (string2 == 0)
                goto INSN_181EDB7DD
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local17 > abilityCooldownState_CurrentCooldown)
                goto INSN_181EDB5CC
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_181EDB76E
            endif

		    INSN_181EDB5CC:
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_181EDB620
            endif

		    if (local53 == 0)
                goto INSN_181EDBA73
            endif

		    INSN_181EDB620:
		    local53[0] = local53

		    if (local53 == 0)
                goto INSN_181EDB673
            endif

		    if (local53 == 0)
                goto INSN_181EDBA99
            endif

		    INSN_181EDB673:
		    local53[1] = local53

		    if (local53 == 0)
                goto INSN_181EDB6C3
            endif

		    if (local53 == 0)
                goto INSN_181EDBAB9
            endif

		    INSN_181EDB6C3:
		    local53[2] = local53

		    if (local53 == 0)
                goto INSN_181EDB713
            endif

		    if (local53 == 0)
                goto INSN_181EDBAD9
            endif

		    INSN_181EDB713:
		    local53[3] = local53

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_181EDB76E:
		    local55 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_181EDB782
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_181EDB786
            endif

		    INSN_181EDB782:

		    INSN_181EDB786:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_181EDB799
            endif

		    if (local17 <= 1800)
                goto INSN_181EDB79C
            endif

		    INSN_181EDB799:
		    ulong local62 = 0

		    INSN_181EDB79C:
		    ulong local64 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local62, local64, 1800, local65) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_181EDB7DD:

		    if ( == 0)
                goto INSN_181EDB84F
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_181EDB84F
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_181EDB84F:

		    if ( == 0)
                goto INSN_181EDB8C1
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_181EDB8C1
            endif
		    ProjectM.Network.NetworkId abilityTarget_Target = this.AbilityTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_181EDB8C1:

		    if ( == 0)
                goto INSN_181EDB933
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_181EDB933
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_181EDB933:
		    return
		    throw new System.NullReferenceException()

		    INSN_181EDB96D:

		    INSN_181EDB98D:

		    INSN_181EDB9AD:

		    INSN_181EDB9CD:

		    INSN_181EDB9ED:

		    INSN_181EDBA13:

		    INSN_181EDBA33:

		    INSN_181EDBA53:

		    INSN_181EDBA73:

		    INSN_181EDBA99:

		    INSN_181EDBAB9:

		    INSN_181EDBAD9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kkbdkefje
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local15 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local15, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbilityCastTimeData_MaxCastTime = single
		    endif
            

		    if (local3 == 0)
                goto INSN_181EDACDA
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_181EDACDA
            endif
		    ulong local20 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_181EDACDA:

		    if (local3 == 0)
                goto INSN_181EDAD56
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_181EDAD0C
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_181EDAD0C:

		    if (boolean4 == False)
                goto INSN_181EDAD56
            endif
		    ulong local29 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_181EDAD56:

		    if (local3 == 0)
                goto INSN_181EDADC4
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_181EDADC4
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181EDADC4:

		    if (local3 == 0)
                goto INSN_181EDAE32
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_181EDAE32
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityTarget_Target = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_181EDAE32:

		    if ( == 0)
                goto INSN_181EDAE73
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_181EDAE73
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_181EDAE73:
		    return


