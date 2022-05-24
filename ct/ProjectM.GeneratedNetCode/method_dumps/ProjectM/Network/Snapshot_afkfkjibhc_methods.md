Type: Snapshot_afkfkjibhc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afkfkjibhc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		ulong local16 = 0

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        if (local16 <= constant32)
		        endif
                
		        System.Object[] local19 = new System.Object[4]

		        if (local19 == 0)
                    goto INSN_18505FA50
                endif

		        if (local19 == 0)
                    goto INSN_185060218
                endif

		        INSN_18505FA50:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_18505FAA2
                endif

		        if (local19 == 0)
                    goto INSN_185060238
                endif

		        INSN_18505FAA2:
		        local19[1] = local19

		        if (local19 == 0)
                    goto INSN_18505FAF2
                endif

		        if (local19 == 0)
                    goto INSN_185060258
                endif

		        INSN_18505FAF2:
		        local19[2] = local19

		        if (local19 == 0)
                    goto INSN_18505FB42
                endif

		        if (local19 == 0)
                    goto INSN_185060278
                endif

		        INSN_18505FB42:
		        local19[3] = local19

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18505FBB0
                endif

		        INSN_18505FBB0:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18505FBC7
                endif

		        if (local16 <= 10)
                    goto INSN_18505FBCA
                endif

		        INSN_18505FBC7:
		        ulong local26 = 0

		        INSN_18505FBCA:
		        ulong local28 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local26, local28, 10, local29) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_18505FE6B
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18505FE6B
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local16 > abilityCooldownData_MaxCooldown)
                goto INSN_18505FC5A
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_18505FDFC
            endif

		    INSN_18505FC5A:
		    System.Object[] local33 = new System.Object[4]

		    if (local33 == 0)
                goto INSN_18505FCAE
            endif

		    if (local33 == 0)
                goto INSN_185060298
            endif

		    INSN_18505FCAE:
		    local33[0] = local33

		    if (local33 == 0)
                goto INSN_18505FD01
            endif

		    if (local33 == 0)
                goto INSN_1850602BE
            endif

		    INSN_18505FD01:
		    local33[1] = local33

		    if (local33 == 0)
                goto INSN_18505FD51
            endif

		    if (local33 == 0)
                goto INSN_1850602DE
            endif

		    INSN_18505FD51:
		    local33[2] = local33

		    if (local33 == 0)
                goto INSN_18505FDA1
            endif

		    if (local33 == 0)
                goto INSN_1850602FE
            endif

		    INSN_18505FDA1:
		    local33[3] = local33

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_18505FDFC:
		    local35 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18505FE10
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_18505FE14
            endif

		    INSN_18505FE10:

		    INSN_18505FE14:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18505FE27
            endif

		    if (local16 <= 1800)
                goto INSN_18505FE2A
            endif

		    INSN_18505FE27:
		    ulong local42 = 0

		    INSN_18505FE2A:
		    ulong local44 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local42, local44, 1800, local45) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18505FE6B:

		    if (item == 0)
                goto INSN_1850600FA
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_18505FECC
            endif

		    netBuffer.Write(local42) //(Double source)

		    INSN_18505FECC:

		    if (string2 == 0)
                goto INSN_1850600FA
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local16 > abilityCooldownState_CurrentCooldown)
                goto INSN_18505FEE9
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_18506008B
            endif

		    INSN_18505FEE9:
		    System.Object[] local52 = new System.Object[4]

		    if (local52 == 0)
                goto INSN_18505FF3D
            endif

		    if (local52 == 0)
                goto INSN_18506031E
            endif

		    INSN_18505FF3D:
		    local52[0] = local52

		    if (local52 == 0)
                goto INSN_18505FF90
            endif

		    if (local52 == 0)
                goto INSN_185060344
            endif

		    INSN_18505FF90:
		    local52[1] = local52

		    if (local52 == 0)
                goto INSN_18505FFE0
            endif

		    if (local52 == 0)
                goto INSN_185060364
            endif

		    INSN_18505FFE0:
		    local52[2] = local52

		    if (local52 == 0)
                goto INSN_185060030
            endif

		    if (local52 == 0)
                goto INSN_185060384
            endif

		    INSN_185060030:
		    local52[3] = local52

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local52) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_18506008B:
		    local54 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18506009F
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_1850600A3
            endif

		    INSN_18506009F:

		    INSN_1850600A3:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1850600B6
            endif

		    if (local16 <= 1800)
                goto INSN_1850600B9
            endif

		    INSN_1850600B6:
		    ulong local61 = 0

		    INSN_1850600B9:
		    ulong local63 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local61, local63, 1800, local64) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1850600FA:

		    if ( == 0)
                goto INSN_18506016C
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_18506016C
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18506016C:

		    if ( == 0)
                goto INSN_1850601DE
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1850601DE
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1850601DE:
		    return
		    throw new System.NullReferenceException()

		    INSN_185060218:

		    INSN_185060238:

		    INSN_185060258:

		    INSN_185060278:

		    INSN_185060298:

		    INSN_1850602BE:

		    INSN_1850602DE:

		    INSN_1850602FE:

		    INSN_18506031E:

		    INSN_185060344:

		    INSN_185060364:

		    INSN_185060384:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afkfkjibhc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local14 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local14, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbilityCastTimeData_MaxCastTime = single
		    endif
            

		    if (local3 == 0)
                goto INSN_18505F685
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_18505F685
            endif
		    ulong local19 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_18505F685:

		    if (local3 == 0)
                goto INSN_18505F701
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_18505F6B7
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18505F6B7:

		    if (boolean4 == False)
                goto INSN_18505F701
            endif
		    ulong local28 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local28, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_18505F701:

		    if (local3 == 0)
                goto INSN_18505F76F
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_18505F76F
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18505F76F:

		    if (local3 == 0)
                goto INSN_18505F7AE
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_18505F7AE
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_18505F7AE:
		    return


