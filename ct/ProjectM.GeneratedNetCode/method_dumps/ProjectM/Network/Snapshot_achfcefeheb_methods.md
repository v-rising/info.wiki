Type: Snapshot_achfcefeheb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achfcefeheb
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
                    goto INSN_1848B4A5D
                endif

		        if (local20 == 0)
                    goto INSN_1848B50DE
                endif

		        INSN_1848B4A5D:
		        local20[0] = local20

		        if (local20 == 0)
                    goto INSN_1848B4AAF
                endif

		        if (local20 == 0)
                    goto INSN_1848B50FE
                endif

		        INSN_1848B4AAF:
		        local20[1] = local20

		        if (local20 == 0)
                    goto INSN_1848B4AFF
                endif

		        if (local20 == 0)
                    goto INSN_1848B511E
                endif

		        INSN_1848B4AFF:
		        local20[2] = local20

		        if (local20 == 0)
                    goto INSN_1848B4B4F
                endif

		        if (local20 == 0)
                    goto INSN_1848B513E
                endif

		        INSN_1848B4B4F:
		        local20[3] = local20

		        System.String string = System.String.Format("Synced Float '(float)AbsorbBuff_AbsorbValue' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local20) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1848B4BBC
                endif

		        INSN_1848B4BBC:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1848B4BD3
                endif

		        if (local17 <= 10000)
                    goto INSN_1848B4BD6
                endif

		        INSN_1848B4BD3:
		        ulong local27 = 0

		        INSN_1848B4BD6:
		        ulong local29 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local27, local29, 10000, local30) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1848B4CFA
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
                goto INSN_1848B4C99
            endif
		    System.Byte buff_Stacks = this.Buff_Stacks

		    netBuffer.Write(buff_Stacks) //(Byte source)

		    INSN_1848B4C99:

		    if (item == 0)
                goto INSN_1848B4CAE
            endif

		    netBuffer.Write(buff_Stacks) //(Double source)

		    INSN_1848B4CAE:

		    if (item == 0)
                goto INSN_1848B4CFA
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1848B4CFA:

		    if (item == 0)
                goto INSN_1848B4D6B
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1848B4D6B
            endif
		    ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1848B4D6B:

		    if ( == 0)
                goto INSN_1848B4DDD
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1848B4DDD
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1848B4DDD:

		    if ( == 0)
                goto INSN_1848B5033
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1848B5033
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration

		    if (local17 > lifeTime_Duration)
                goto INSN_1848B4E24
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1848B4FC6
            endif

		    INSN_1848B4E24:
		    System.Object[] local57 = new System.Object[4]

		    if (local57 == 0)
                goto INSN_1848B4E78
            endif

		    if (local57 == 0)
                goto INSN_1848B515E
            endif

		    INSN_1848B4E78:
		    local57[0] = local57

		    if (local57 == 0)
                goto INSN_1848B4ECB
            endif

		    if (local57 == 0)
                goto INSN_1848B5184
            endif

		    INSN_1848B4ECB:
		    local57[1] = local57

		    if (local57 == 0)
                goto INSN_1848B4F1B
            endif

		    if (local57 == 0)
                goto INSN_1848B51A4
            endif

		    INSN_1848B4F1B:
		    local57[2] = local57

		    if (local57 == 0)
                goto INSN_1848B4F6B
            endif

		    if (local57 == 0)
                goto INSN_1848B51C4
            endif

		    INSN_1848B4F6B:
		    local57[3] = local57

		    System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local57) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1848B4FC6:
		    local59 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1848B4FD9
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1848B4FDC
            endif

		    INSN_1848B4FD9:

		    INSN_1848B4FDC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1848B4FF0
            endif

		    if (local17 <= 10000)
                goto INSN_1848B4FF3
            endif

		    INSN_1848B4FF0:
		    ulong local66 = 0

		    INSN_1848B4FF3:
		    ulong local68 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local66, local68, 10000, local69) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848B5033:

		    if ( == 0)
                goto INSN_1848B50A5
            endif
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_1848B50A5
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1848B50A5:
		    return
		    throw new System.NullReferenceException()

		    INSN_1848B50DE:

		    INSN_1848B50FE:

		    INSN_1848B511E:

		    INSN_1848B513E:

		    INSN_1848B515E:

		    INSN_1848B5184:

		    INSN_1848B51A4:

		    INSN_1848B51C4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achfcefeheb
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

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local15, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbsorbBuff_AbsorbValue = single
		    endif
            

		    if (local3 == 0)
                goto INSN_1848B4649
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1848B45FB
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.Buff_Stacks = byte

		    INSN_1848B45FB:

		    if (boolean3 == False)
                goto INSN_1848B460F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1848B460F:

		    if (boolean4 == False)
                goto INSN_1848B4640
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1848B4640:

		    INSN_1848B4649:

		    if (local3 == 0)
                goto INSN_1848B46B7
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1848B46B7
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityCreator_Creator = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848B46B7:

		    if (local3 == 0)
                goto INSN_1848B46F6
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1848B46F6
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_1848B46F6:

		    if (local3 == 0)
                goto INSN_1848B474E
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_1848B474E
            endif
		    ulong local43 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local43, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single2

		    INSN_1848B474E:

		    if ( == 0)
                goto INSN_1848B47BE
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_1848B47BE
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848B47BE:
		    return


