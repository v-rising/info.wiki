Type: Snapshot_fghjdfkid


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fghjdfkid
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
                    goto INSN_183637133
                endif

		        if (local20 == 0)
                    goto INSN_18363796D
                endif

		        INSN_183637133:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_183637185
                endif

		        if (local20 == 0)
                    goto INSN_18363798D
                endif

		        INSN_183637185:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_1836371D5
                endif

		        if (local20 == 0)
                    goto INSN_1836379AD
                endif

		        INSN_1836371D5:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_183637225
                endif

		        if (local20 == 0)
                    goto INSN_1836379CD
                endif

		        INSN_183637225:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183637293
                endif

		        INSN_183637293:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1836372AA
                endif

		        if (local17 <= 10)
                    goto INSN_1836372AD
                endif

		        INSN_1836372AA:
		        ulong local27 = 0

		        INSN_1836372AD:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_18363754E
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18363754E
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local17 > abilityCooldownData_MaxCooldown)
                goto INSN_18363733D
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_1836374DF
            endif

		    INSN_18363733D:
		    System.Object[] local34 = new System.Object[4]

		    if (local34 == 0)
                goto INSN_183637391
            endif

		    if (local34 == 0)
                goto INSN_1836379ED
            endif

		    INSN_183637391:
		    local34[0] = local34

		    if (local34 == 0)
                goto INSN_1836373E4
            endif

		    if (local34 == 0)
                goto INSN_183637A13
            endif

		    INSN_1836373E4:
		    local34[1] = local34

		    if (local34 == 0)
                goto INSN_183637434
            endif

		    if (local34 == 0)
                goto INSN_183637A33
            endif

		    INSN_183637434:
		    local34[2] = local34

		    if (local34 == 0)
                goto INSN_183637484
            endif

		    if (local34 == 0)
                goto INSN_183637A53
            endif

		    INSN_183637484:
		    local34[3] = local34

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_1836374DF:
		    local36 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1836374F3
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_1836374F7
            endif

		    INSN_1836374F3:

		    INSN_1836374F7:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18363750A
            endif

		    if (local17 <= 1800)
                goto INSN_18363750D
            endif

		    INSN_18363750A:
		    ulong local43 = 0

		    INSN_18363750D:
		    ulong local45 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local43, local45, 1800, local46) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18363754E:

		    if (item == 0)
                goto INSN_1836377DD
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_1836375AF
            endif

		    netBuffer.Write(local43) //(Double source)

		    INSN_1836375AF:

		    if (string2 == 0)
                goto INSN_1836377DD
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local17 > abilityCooldownState_CurrentCooldown)
                goto INSN_1836375CC
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_18363776E
            endif

		    INSN_1836375CC:
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_183637620
            endif

		    if (local53 == 0)
                goto INSN_183637A73
            endif

		    INSN_183637620:
		    local53[0] = local53

		    if (local53 == 0)
                goto INSN_183637673
            endif

		    if (local53 == 0)
                goto INSN_183637A99
            endif

		    INSN_183637673:
		    local53[1] = local53

		    if (local53 == 0)
                goto INSN_1836376C3
            endif

		    if (local53 == 0)
                goto INSN_183637AB9
            endif

		    INSN_1836376C3:
		    local53[2] = local53

		    if (local53 == 0)
                goto INSN_183637713
            endif

		    if (local53 == 0)
                goto INSN_183637AD9
            endif

		    INSN_183637713:
		    local53[3] = local53

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_18363776E:
		    local55 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183637782
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_183637786
            endif

		    INSN_183637782:

		    INSN_183637786:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183637799
            endif

		    if (local17 <= 1800)
                goto INSN_18363779C
            endif

		    INSN_183637799:
		    ulong local62 = 0

		    INSN_18363779C:
		    ulong local64 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local62, local64, 1800, local65) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1836377DD:

		    if ( == 0)
                goto INSN_18363784F
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_18363784F
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18363784F:

		    if ( == 0)
                goto INSN_1836378C1
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1836378C1
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1836378C1:

		    if ( == 0)
                goto INSN_183637933
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183637933
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183637933:
		    return
		    throw new System.NullReferenceException()

		    INSN_18363796D:

		    INSN_18363798D:

		    INSN_1836379AD:

		    INSN_1836379CD:

		    INSN_1836379ED:

		    INSN_183637A13:

		    INSN_183637A33:

		    INSN_183637A53:

		    INSN_183637A73:

		    INSN_183637A99:

		    INSN_183637AB9:

		    INSN_183637AD9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fghjdfkid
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
                goto INSN_183636CDA
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183636CDA
            endif
		    ulong local20 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_183636CDA:

		    if (local3 == 0)
                goto INSN_183636D56
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183636D0C
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183636D0C:

		    if (boolean4 == False)
                goto INSN_183636D56
            endif
		    ulong local29 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_183636D56:

		    if (local3 == 0)
                goto INSN_183636DC4
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_183636DC4
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183636DC4:

		    if (local3 == 0)
                goto INSN_183636E03
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_183636E03
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_183636E03:

		    if ( == 0)
                goto INSN_183636E73
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_183636E73
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183636E73:
		    return


