Type: Snapshot_akdddhikjj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akdddhikjj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 14 = 14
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
                    goto INSN_1849DA2BD
                endif

		        if (local20 == 0)
                    goto INSN_1849DA93E
                endif

		        INSN_1849DA2BD:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_1849DA30F
                endif

		        if (local20 == 0)
                    goto INSN_1849DA95E
                endif

		        INSN_1849DA30F:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_1849DA35F
                endif

		        if (local20 == 0)
                    goto INSN_1849DA97E
                endif

		        INSN_1849DA35F:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_1849DA3AF
                endif

		        if (local20 == 0)
                    goto INSN_1849DA99E
                endif

		        INSN_1849DA3AF:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)AbsorbBuff_AbsorbValue' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1849DA41C
                endif

		        INSN_1849DA41C:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1849DA433
                endif

		        if (local17 <= 10000)
                    goto INSN_1849DA436
                endif

		        INSN_1849DA433:
		        ulong local27 = 0

		        INSN_1849DA436:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10000, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1849DA55A
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1849DA4F9
            endif
		    System.Byte buff_Stacks = this.Buff_Stacks

		    netBuffer.Write(buff_Stacks) //(Byte source)

		    INSN_1849DA4F9:

		    if (item == 0)
                goto INSN_1849DA50E
            endif

		    netBuffer.Write(buff_Stacks) //(Double source)

		    INSN_1849DA50E:

		    if (item == 0)
                goto INSN_1849DA55A
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1849DA55A:

		    if (item == 0)
                goto INSN_1849DA5CB
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1849DA5CB
            endif
		    ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1849DA5CB:

		    if ( == 0)
                goto INSN_1849DA63D
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1849DA63D
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1849DA63D:

		    if ( == 0)
                goto INSN_1849DA893
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1849DA893
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration

		    if (local17 > lifeTime_Duration)
                goto INSN_1849DA684
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1849DA826
            endif

		    INSN_1849DA684:
		    System.Object[] local57 = new System.Object[4]

		    if (local57 == 0)
                goto INSN_1849DA6D8
            endif

		    if (local57 == 0)
                goto INSN_1849DA9BE
            endif

		    INSN_1849DA6D8:
		    local57[0] = local57

		    if (local57 == 0)
                goto INSN_1849DA72B
            endif

		    if (local57 == 0)
                goto INSN_1849DA9E4
            endif

		    INSN_1849DA72B:
		    local57[1] = local57

		    if (local57 == 0)
                goto INSN_1849DA77B
            endif

		    if (local57 == 0)
                goto INSN_1849DAA04
            endif

		    INSN_1849DA77B:
		    local57[2] = local57

		    if (local57 == 0)
                goto INSN_1849DA7CB
            endif

		    if (local57 == 0)
                goto INSN_1849DAA24
            endif

		    INSN_1849DA7CB:
		    local57[3] = local57

		    System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local57) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1849DA826:
		    local59 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1849DA839
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1849DA83C
            endif

		    INSN_1849DA839:

		    INSN_1849DA83C:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1849DA850
            endif

		    if (local17 <= 10000)
                goto INSN_1849DA853
            endif

		    INSN_1849DA850:
		    ulong local66 = 0

		    INSN_1849DA853:
		    ulong local68 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local66, local68, 10000, local69) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1849DA893:

		    if ( == 0)
                goto INSN_1849DA905
            endif
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_1849DA905
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1849DA905:
		    return
		    throw new System.NullReferenceException()

		    INSN_1849DA93E:

		    INSN_1849DA95E:

		    INSN_1849DA97E:

		    INSN_1849DA99E:

		    INSN_1849DA9BE:

		    INSN_1849DA9E4:

		    INSN_1849DAA04:

		    INSN_1849DAA24:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akdddhikjj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)

		if (constant1 == 0)
		endif
        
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

		if (local3 == 0)
            goto INSN_1849D9E49
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_1849D9E49
        endif
		ulong local15 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local15, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.AbsorbBuff_AbsorbValue = single

		INSN_1849D9E49:

		if (local3 == 0)
            goto INSN_1849D9ED9
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_1849D9E8B
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.Buff_Stacks = byte

		INSN_1849D9E8B:

		if (boolean3 == False)
            goto INSN_1849D9E9F
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1849D9E9F:

		if (boolean4 == False)
            goto INSN_1849D9ED0
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Buff_Target = networkId

		INSN_1849D9ED0:

		INSN_1849D9ED9:

		if (local3 == 0)
            goto INSN_1849D9F47
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1849D9F47
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849D9F47:

		if (local3 == 0)
            goto INSN_1849D9F86
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1849D9F86
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1849D9F86:

		if (local3 == 0)
            goto INSN_1849D9FDE
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1849D9FDE
        endif
		ulong local43 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local43, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single2

		INSN_1849D9FDE:

		if ( == 0)
            goto INSN_1849DA01F
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1849DA01F
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_1849DA01F:
		return


