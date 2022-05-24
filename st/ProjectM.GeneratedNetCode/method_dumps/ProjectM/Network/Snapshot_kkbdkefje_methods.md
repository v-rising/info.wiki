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
                    goto INSN_18043AF13
                endif

		        if (local20 == 0)
                    goto INSN_18043B74D
                endif

		        INSN_18043AF13:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_18043AF65
                endif

		        if (local20 == 0)
                    goto INSN_18043B76D
                endif

		        INSN_18043AF65:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_18043AFB5
                endif

		        if (local20 == 0)
                    goto INSN_18043B78D
                endif

		        INSN_18043AFB5:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_18043B005
                endif

		        if (local20 == 0)
                    goto INSN_18043B7AD
                endif

		        INSN_18043B005:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18043B073
                endif

		        INSN_18043B073:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18043B08A
                endif

		        if (local17 <= 10)
                    goto INSN_18043B08D
                endif

		        INSN_18043B08A:
		        ulong local27 = 0

		        INSN_18043B08D:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_18043B32E
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18043B32E
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local17 > abilityCooldownData_MaxCooldown)
                goto INSN_18043B11D
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_18043B2BF
            endif

		    INSN_18043B11D:
		    System.Object[] local34 = new System.Object[4]

		    if (local34 == 0)
                goto INSN_18043B171
            endif

		    if (local34 == 0)
                goto INSN_18043B7CD
            endif

		    INSN_18043B171:
		    local34[0] = local34

		    if (local34 == 0)
                goto INSN_18043B1C4
            endif

		    if (local34 == 0)
                goto INSN_18043B7F3
            endif

		    INSN_18043B1C4:
		    local34[1] = local34

		    if (local34 == 0)
                goto INSN_18043B214
            endif

		    if (local34 == 0)
                goto INSN_18043B813
            endif

		    INSN_18043B214:
		    local34[2] = local34

		    if (local34 == 0)
                goto INSN_18043B264
            endif

		    if (local34 == 0)
                goto INSN_18043B833
            endif

		    INSN_18043B264:
		    local34[3] = local34

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_18043B2BF:
		    local36 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18043B2D3
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_18043B2D7
            endif

		    INSN_18043B2D3:

		    INSN_18043B2D7:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18043B2EA
            endif

		    if (local17 <= 1800)
                goto INSN_18043B2ED
            endif

		    INSN_18043B2EA:
		    ulong local43 = 0

		    INSN_18043B2ED:
		    ulong local45 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local43, local45, 1800, local46) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18043B32E:

		    if (item == 0)
                goto INSN_18043B5BD
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_18043B38F
            endif

		    netBuffer.Write(local43) //(Double source)

		    INSN_18043B38F:

		    if (string2 == 0)
                goto INSN_18043B5BD
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local17 > abilityCooldownState_CurrentCooldown)
                goto INSN_18043B3AC
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_18043B54E
            endif

		    INSN_18043B3AC:
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_18043B400
            endif

		    if (local53 == 0)
                goto INSN_18043B853
            endif

		    INSN_18043B400:
		    local53[0] = local53

		    if (local53 == 0)
                goto INSN_18043B453
            endif

		    if (local53 == 0)
                goto INSN_18043B879
            endif

		    INSN_18043B453:
		    local53[1] = local53

		    if (local53 == 0)
                goto INSN_18043B4A3
            endif

		    if (local53 == 0)
                goto INSN_18043B899
            endif

		    INSN_18043B4A3:
		    local53[2] = local53

		    if (local53 == 0)
                goto INSN_18043B4F3
            endif

		    if (local53 == 0)
                goto INSN_18043B8B9
            endif

		    INSN_18043B4F3:
		    local53[3] = local53

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_18043B54E:
		    local55 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18043B562
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_18043B566
            endif

		    INSN_18043B562:

		    INSN_18043B566:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18043B579
            endif

		    if (local17 <= 1800)
                goto INSN_18043B57C
            endif

		    INSN_18043B579:
		    ulong local62 = 0

		    INSN_18043B57C:
		    ulong local64 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local62, local64, 1800, local65) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18043B5BD:

		    if ( == 0)
                goto INSN_18043B62F
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_18043B62F
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18043B62F:

		    if ( == 0)
                goto INSN_18043B6A1
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_18043B6A1
            endif
		    ProjectM.Network.NetworkId abilityTarget_Target = this.AbilityTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18043B6A1:

		    if ( == 0)
                goto INSN_18043B713
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_18043B713
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18043B713:
		    return
		    throw new System.NullReferenceException()

		    INSN_18043B74D:

		    INSN_18043B76D:

		    INSN_18043B78D:

		    INSN_18043B7AD:

		    INSN_18043B7CD:

		    INSN_18043B7F3:

		    INSN_18043B813:

		    INSN_18043B833:

		    INSN_18043B853:

		    INSN_18043B879:

		    INSN_18043B899:

		    INSN_18043B8B9:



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
                goto INSN_18043AABA
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_18043AABA
            endif
		    ulong local20 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_18043AABA:

		    if (local3 == 0)
                goto INSN_18043AB36
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_18043AAEC
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18043AAEC:

		    if (boolean4 == False)
                goto INSN_18043AB36
            endif
		    ulong local29 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_18043AB36:

		    if (local3 == 0)
                goto INSN_18043ABA4
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_18043ABA4
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18043ABA4:

		    if (local3 == 0)
                goto INSN_18043AC12
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_18043AC12
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityTarget_Target = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18043AC12:

		    if ( == 0)
                goto INSN_18043AC53
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_18043AC53
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_18043AC53:
		    return


