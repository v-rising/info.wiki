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
                    goto INSN_1839266C0
                endif

		        if (local19 == 0)
                    goto INSN_183926E88
                endif

		        INSN_1839266C0:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_183926712
                endif

		        if (local19 == 0)
                    goto INSN_183926EA8
                endif

		        INSN_183926712:
		        local19[1] = local19

		        if (local19 == 0)
                    goto INSN_183926762
                endif

		        if (local19 == 0)
                    goto INSN_183926EC8
                endif

		        INSN_183926762:
		        local19[2] = local19

		        if (local19 == 0)
                    goto INSN_1839267B2
                endif

		        if (local19 == 0)
                    goto INSN_183926EE8
                endif

		        INSN_1839267B2:
		        local19[3] = local19

		        System.String string = System.String.Format("Synced Float '(float)AbilityCastTimeData_MaxCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183926820
                endif

		        INSN_183926820:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_183926837
                endif

		        if (local16 <= 10)
                    goto INSN_18392683A
                endif

		        INSN_183926837:
		        ulong local26 = 0

		        INSN_18392683A:
		        ulong local28 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local26, local28, 10, local29) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_183926ADB
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183926ADB
            endif
		    System.Single abilityCooldownData_MaxCooldown = this.AbilityCooldownData_MaxCooldown

		    if (local16 > abilityCooldownData_MaxCooldown)
                goto INSN_1839268CA
            endif

		    if (abilityCooldownData_MaxCooldown <= 1800)
                goto INSN_183926A6C
            endif

		    INSN_1839268CA:
		    System.Object[] local33 = new System.Object[4]

		    if (local33 == 0)
                goto INSN_18392691E
            endif

		    if (local33 == 0)
                goto INSN_183926F08
            endif

		    INSN_18392691E:
		    local33[0] = local33

		    if (local33 == 0)
                goto INSN_183926971
            endif

		    if (local33 == 0)
                goto INSN_183926F2E
            endif

		    INSN_183926971:
		    local33[1] = local33

		    if (local33 == 0)
                goto INSN_1839269C1
            endif

		    if (local33 == 0)
                goto INSN_183926F4E
            endif

		    INSN_1839269C1:
		    local33[2] = local33

		    if (local33 == 0)
                goto INSN_183926A11
            endif

		    if (local33 == 0)
                goto INSN_183926F6E
            endif

		    INSN_183926A11:
		    local33[3] = local33

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityCooldownData_MaxCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityCooldownData_MaxCooldown2 = this.AbilityCooldownData_MaxCooldown

		    INSN_183926A6C:
		    local35 = abilityCooldownData_MaxCooldown2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183926A80
            endif

		    if (abilityCooldownData_MaxCooldown2 <= 1800)
                goto INSN_183926A84
            endif

		    INSN_183926A80:

		    INSN_183926A84:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183926A97
            endif

		    if (local16 <= 1800)
                goto INSN_183926A9A
            endif

		    INSN_183926A97:
		    ulong local42 = 0

		    INSN_183926A9A:
		    ulong local44 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local42, local44, 1800, local45) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183926ADB:

		    if (item == 0)
                goto INSN_183926D6A
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_183926B3C
            endif

		    netBuffer.Write(local42) //(Double source)

		    INSN_183926B3C:

		    if (string2 == 0)
                goto INSN_183926D6A
            endif
		    System.Single abilityCooldownState_CurrentCooldown = this.AbilityCooldownState_CurrentCooldown

		    if (local16 > abilityCooldownState_CurrentCooldown)
                goto INSN_183926B59
            endif

		    if (abilityCooldownState_CurrentCooldown <= 1800)
                goto INSN_183926CFB
            endif

		    INSN_183926B59:
		    System.Object[] local52 = new System.Object[4]

		    if (local52 == 0)
                goto INSN_183926BAD
            endif

		    if (local52 == 0)
                goto INSN_183926F8E
            endif

		    INSN_183926BAD:
		    local52[0] = local52

		    if (local52 == 0)
                goto INSN_183926C00
            endif

		    if (local52 == 0)
                goto INSN_183926FB4
            endif

		    INSN_183926C00:
		    local52[1] = local52

		    if (local52 == 0)
                goto INSN_183926C50
            endif

		    if (local52 == 0)
                goto INSN_183926FD4
            endif

		    INSN_183926C50:
		    local52[2] = local52

		    if (local52 == 0)
                goto INSN_183926CA0
            endif

		    if (local52 == 0)
                goto INSN_183926FF4
            endif

		    INSN_183926CA0:
		    local52[3] = local52

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityCooldownState_CurrentCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local52) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityCooldownState_CurrentCooldown2 = this.AbilityCooldownState_CurrentCooldown

		    INSN_183926CFB:
		    local54 = abilityCooldownState_CurrentCooldown2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183926D0F
            endif

		    if (abilityCooldownState_CurrentCooldown2 <= 1800)
                goto INSN_183926D13
            endif

		    INSN_183926D0F:

		    INSN_183926D13:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_183926D26
            endif

		    if (local16 <= 1800)
                goto INSN_183926D29
            endif

		    INSN_183926D26:
		    ulong local61 = 0

		    INSN_183926D29:
		    ulong local63 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local61, local63, 1800, local64) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183926D6A:

		    if ( == 0)
                goto INSN_183926DDC
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string3 == 0)
                goto INSN_183926DDC
            endif
		    ProjectM.Network.NetworkId abilityState_GroupEntity = this.AbilityState_GroupEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityState_GroupEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183926DDC:

		    if ( == 0)
                goto INSN_183926E4E
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183926E4E
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_183926E4E:
		    return
		    throw new System.NullReferenceException()

		    INSN_183926E88:

		    INSN_183926EA8:

		    INSN_183926EC8:

		    INSN_183926EE8:

		    INSN_183926F08:

		    INSN_183926F2E:

		    INSN_183926F4E:

		    INSN_183926F6E:

		    INSN_183926F8E:

		    INSN_183926FB4:

		    INSN_183926FD4:

		    INSN_183926FF4:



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
                goto INSN_1839262F5
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1839262F5
            endif
		    ulong local19 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownData_MaxCooldown = single2

		    INSN_1839262F5:

		    if (local3 == 0)
                goto INSN_183926371
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183926327
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183926327:

		    if (boolean4 == False)
                goto INSN_183926371
            endif
		    ulong local28 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local28, 1800, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityCooldownState_CurrentCooldown = single3

		    INSN_183926371:

		    if (local3 == 0)
                goto INSN_1839263DF
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1839263DF
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityState_GroupEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1839263DF:

		    if (local3 == 0)
                goto INSN_18392641E
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_18392641E
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_18392641E:
		    return


