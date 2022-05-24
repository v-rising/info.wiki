Type: Snapshot_akdhbfiiid


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akdhbfiiid
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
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
                    goto INSN_18321E0AA
                endif

		        if (local19 == 0)
                    goto INSN_18321E6B9
                endif

		        INSN_18321E0AA:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_18321E0FC
                endif

		        if (local19 == 0)
                    goto INSN_18321E6D9
                endif

		        INSN_18321E0FC:
		        local19[1] = local19

		        if (local19 == 0)
                    goto INSN_18321E14C
                endif

		        if (local19 == 0)
                    goto INSN_18321E6F9
                endif

		        INSN_18321E14C:
		        local19[2] = local19

		        if (local19 == 0)
                    goto INSN_18321E19C
                endif

		        if (local19 == 0)
                    goto INSN_18321E719
                endif

		        INSN_18321E19C:
		        local19[3] = local19

		        System.String string = System.String.Format("Synced Float '(float)AbsorbBuff_AbsorbValue' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18321E209
                endif

		        INSN_18321E209:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_18321E220
                endif

		        if (local16 <= 10000)
                    goto INSN_18321E223
                endif

		        INSN_18321E220:
		        ulong local26 = 0

		        INSN_18321E223:
		        ulong local28 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local26, local28, 10000, local29) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_18321E347
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18321E2E6
            endif
		    System.Byte buff_Stacks = this.Buff_Stacks

		    netBuffer.Write(buff_Stacks) //(Byte source)

		    INSN_18321E2E6:

		    if (item == 0)
                goto INSN_18321E2FB
            endif

		    netBuffer.Write(buff_Stacks) //(Double source)

		    INSN_18321E2FB:

		    if (item == 0)
                goto INSN_18321E347
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18321E347:

		    if (item == 0)
                goto INSN_18321E3B8
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18321E3B8
            endif
		    ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18321E3B8:

		    if ( == 0)
                goto INSN_18321E42A
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_18321E42A
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18321E42A:

		    if ( == 0)
                goto INSN_18321E680
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_18321E680
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration

		    if (local16 > lifeTime_Duration)
                goto INSN_18321E471
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_18321E613
            endif

		    INSN_18321E471:
		    System.Object[] local56 = new System.Object[4]

		    if (local56 == 0)
                goto INSN_18321E4C5
            endif

		    if (local56 == 0)
                goto INSN_18321E739
            endif

		    INSN_18321E4C5:
		    local56[0] = local56

		    if (local56 == 0)
                goto INSN_18321E518
            endif

		    if (local56 == 0)
                goto INSN_18321E75F
            endif

		    INSN_18321E518:
		    local56[1] = local56

		    if (local56 == 0)
                goto INSN_18321E568
            endif

		    if (local56 == 0)
                goto INSN_18321E77F
            endif

		    INSN_18321E568:
		    local56[2] = local56

		    if (local56 == 0)
                goto INSN_18321E5B8
            endif

		    if (local56 == 0)
                goto INSN_18321E79F
            endif

		    INSN_18321E5B8:
		    local56[3] = local56

		    System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local56) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_18321E613:
		    local58 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18321E626
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_18321E629
            endif

		    INSN_18321E626:

		    INSN_18321E629:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18321E63D
            endif

		    if (local16 <= 10000)
                goto INSN_18321E640
            endif

		    INSN_18321E63D:
		    ulong local65 = 0

		    INSN_18321E640:
		    ulong local67 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local65, local67, 10000, local68) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18321E680:
		    return
		    throw new System.NullReferenceException()

		    INSN_18321E6B9:

		    INSN_18321E6D9:

		    INSN_18321E6F9:

		    INSN_18321E719:

		    INSN_18321E739:

		    INSN_18321E75F:

		    INSN_18321E77F:

		    INSN_18321E79F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akdhbfiiid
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

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local14, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.AbsorbBuff_AbsorbValue = single
		    endif
            

		    if (local3 == 0)
                goto INSN_18321DD0E
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_18321DCC3
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.Buff_Stacks = byte

		    INSN_18321DCC3:

		    if (boolean3 == False)
                goto INSN_18321DCD7
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18321DCD7:

		    if (boolean4 == False)
                goto INSN_18321DD08
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_18321DD08:

		    INSN_18321DD0E:

		    if (local3 == 0)
                goto INSN_18321DD7C
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_18321DD7C
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityCreator_Creator = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18321DD7C:

		    if (local3 == 0)
                goto INSN_18321DDBB
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_18321DDBB
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_18321DDBB:

		    if (local3 == 0)
                goto INSN_18321DE13
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_18321DE13
            endif
		    ulong local42 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local42, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single2

		    INSN_18321DE13:
		    return


