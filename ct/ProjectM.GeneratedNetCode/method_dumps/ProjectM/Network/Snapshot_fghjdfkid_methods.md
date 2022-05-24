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
                    goto INSN_184DBC2E3
                endif

		        if (local20 == 0)
                    goto INSN_184DBCB1D
                endif

		        INSN_184DBC2E3:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_184DBC335
                endif

		        if (local20 == 0)
                    goto INSN_184DBCB3D
                endif

		        INSN_184DBC335:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_184DBC385
                endif

		        if (local20 == 0)
                    goto INSN_184DBCB5D
                endif

		        INSN_184DBC385:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_184DBC3D5
                endif

		        if (local20 == 0)
                    goto INSN_184DBCB7D
                endif

		        INSN_184DBC3D5:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184DBC443
                endif

		        INSN_184DBC443:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_184DBC45A
                endif

		        if (local17 <= 10)
                    goto INSN_184DBC45D
                endif

		        INSN_184DBC45A:
		        ulong local27 = 0

		        INSN_184DBC45D:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_184DBC6FE
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184DBC6FE
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local17 > abilityCooldownData_MaxCooldown)
                goto INSN_184DBC4ED
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_184DBC68F
            endif

		    INSN_184DBC4ED:
		    System.Object[] local34 = new System.Object[4]

		    if (local34 == 0)
                goto INSN_184DBC541
            endif

		    if (local34 == 0)
                goto INSN_184DBCB9D
            endif

		    INSN_184DBC541:
		    local34[0] = local34

		    if (local34 == 0)
                goto INSN_184DBC594
            endif

		    if (local34 == 0)
                goto INSN_184DBCBC3
            endif

		    INSN_184DBC594:
		    local34[1] = local34

		    if (local34 == 0)
                goto INSN_184DBC5E4
            endif

		    if (local34 == 0)
                goto INSN_184DBCBE3
            endif

		    INSN_184DBC5E4:
		    local34[2] = local34

		    if (local34 == 0)
                goto INSN_184DBC634
            endif

		    if (local34 == 0)
                goto INSN_184DBCC03
            endif

		    INSN_184DBC634:
		    local34[3] = local34

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_184DBC68F:
		    local36 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184DBC6A3
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_184DBC6A7
            endif

		    INSN_184DBC6A3:

		    INSN_184DBC6A7:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184DBC6BA
            endif

		    if (local17 <= 1800)
                goto INSN_184DBC6BD
            endif

		    INSN_184DBC6BA:
		    ulong local43 = 0

		    INSN_184DBC6BD:
		    ulong local45 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local43, local45, 1800, local46) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184DBC6FE:

		    if (item == 0)
                goto INSN_184DBC98D
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_184DBC75F
            endif

		    netBuffer.Write(local43) //(Double source)

		    INSN_184DBC75F:

		    if (string2 == 0)
                goto INSN_184DBC98D
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local17 > abilityCooldownState_CurrentCooldown)
                goto INSN_184DBC77C
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_184DBC91E
            endif

		    INSN_184DBC77C:
		    System.Object[] local53 = new System.Object[4]

		    if (local53 == 0)
                goto INSN_184DBC7D0
            endif

		    if (local53 == 0)
                goto INSN_184DBCC23
            endif

		    INSN_184DBC7D0:
		    local53[0] = local53

		    if (local53 == 0)
                goto INSN_184DBC823
            endif

		    if (local53 == 0)
                goto INSN_184DBCC49
            endif

		    INSN_184DBC823:
		    local53[1] = local53

		    if (local53 == 0)
                goto INSN_184DBC873
            endif

		    if (local53 == 0)
                goto INSN_184DBCC69
            endif

		    INSN_184DBC873:
		    local53[2] = local53

		    if (local53 == 0)
                goto INSN_184DBC8C3
            endif

		    if (local53 == 0)
                goto INSN_184DBCC89
            endif

		    INSN_184DBC8C3:
		    local53[3] = local53

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_184DBC91E:
		    local55 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184DBC932
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_184DBC936
            endif

		    INSN_184DBC932:

		    INSN_184DBC936:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184DBC949
            endif

		    if (local17 <= 1800)
                goto INSN_184DBC94C
            endif

		    INSN_184DBC949:
		    ulong local62 = 0

		    INSN_184DBC94C:
		    ulong local64 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local62, local64, 1800, local65) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184DBC98D:

		    if ( == 0)
                goto INSN_184DBC9FF
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_184DBC9FF
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184DBC9FF:

		    if ( == 0)
                goto INSN_184DBCA71
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184DBCA71
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184DBCA71:

		    if ( == 0)
                goto INSN_184DBCAE3
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184DBCAE3
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184DBCAE3:
		    return
		    throw new System.NullReferenceException()

		    INSN_184DBCB1D:

		    INSN_184DBCB3D:

		    INSN_184DBCB5D:

		    INSN_184DBCB7D:

		    INSN_184DBCB9D:

		    INSN_184DBCBC3:

		    INSN_184DBCBE3:

		    INSN_184DBCC03:

		    INSN_184DBCC23:

		    INSN_184DBCC49:

		    INSN_184DBCC69:

		    INSN_184DBCC89:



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
                goto INSN_184DBBE8A
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184DBBE8A
            endif
		    ulong local20 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_184DBBE8A:

		    if (local3 == 0)
                goto INSN_184DBBF06
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184DBBEBC
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184DBBEBC:

		    if (boolean4 == False)
                goto INSN_184DBBF06
            endif
		    ulong local29 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_184DBBF06:

		    if (local3 == 0)
                goto INSN_184DBBF74
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184DBBF74
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DBBF74:

		    if (local3 == 0)
                goto INSN_184DBBFB3
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184DBBFB3
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_184DBBFB3:

		    if ( == 0)
                goto INSN_184DBC023
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_184DBC023
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DBC023:
		    return


