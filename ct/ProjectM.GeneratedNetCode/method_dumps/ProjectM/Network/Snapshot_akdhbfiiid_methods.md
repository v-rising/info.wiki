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
                    goto INSN_1849DAFDA
                endif

		        if (local19 == 0)
                    goto INSN_1849DB5E9
                endif

		        INSN_1849DAFDA:
		        local19[0] = local19

		        if (local19 == 0)
                    goto INSN_1849DB02C
                endif

		        if (local19 == 0)
                    goto INSN_1849DB609
                endif

		        INSN_1849DB02C:
		        local19[1] = local19

		        if (local19 == 0)
                    goto INSN_1849DB07C
                endif

		        if (local19 == 0)
                    goto INSN_1849DB629
                endif

		        INSN_1849DB07C:
		        local19[2] = local19

		        if (local19 == 0)
                    goto INSN_1849DB0CC
                endif

		        if (local19 == 0)
                    goto INSN_1849DB649
                endif

		        INSN_1849DB0CC:
		        local19[3] = local19

		        System.String string = System.String.Format("Synced Float '(float)AbsorbBuff_AbsorbValue' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local19) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1849DB139
                endif

		        INSN_1849DB139:

		        [instruction error - managed method being called is null]

		        if (string != 0)
                    goto INSN_1849DB150
                endif

		        if (local16 <= 10000)
                    goto INSN_1849DB153
                endif

		        INSN_1849DB150:
		        ulong local26 = 0

		        INSN_1849DB153:
		        ulong local28 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local26, local28, 10000, local29) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1849DB277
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
                goto INSN_1849DB216
            endif
		    System.Byte buff_Stacks = this.Buff_Stacks

		    netBuffer.Write(buff_Stacks) //(Byte source)

		    INSN_1849DB216:

		    if (item == 0)
                goto INSN_1849DB22B
            endif

		    netBuffer.Write(buff_Stacks) //(Double source)

		    INSN_1849DB22B:

		    if (item == 0)
                goto INSN_1849DB277
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1849DB277:

		    if (item == 0)
                goto INSN_1849DB2E8
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1849DB2E8
            endif
		    ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1849DB2E8:

		    if ( == 0)
                goto INSN_1849DB35A
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1849DB35A
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1849DB35A:

		    if ( == 0)
                goto INSN_1849DB5B0
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1849DB5B0
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration

		    if (local16 > lifeTime_Duration)
                goto INSN_1849DB3A1
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1849DB543
            endif

		    INSN_1849DB3A1:
		    System.Object[] local56 = new System.Object[4]

		    if (local56 == 0)
                goto INSN_1849DB3F5
            endif

		    if (local56 == 0)
                goto INSN_1849DB669
            endif

		    INSN_1849DB3F5:
		    local56[0] = local56

		    if (local56 == 0)
                goto INSN_1849DB448
            endif

		    if (local56 == 0)
                goto INSN_1849DB68F
            endif

		    INSN_1849DB448:
		    local56[1] = local56

		    if (local56 == 0)
                goto INSN_1849DB498
            endif

		    if (local56 == 0)
                goto INSN_1849DB6AF
            endif

		    INSN_1849DB498:
		    local56[2] = local56

		    if (local56 == 0)
                goto INSN_1849DB4E8
            endif

		    if (local56 == 0)
                goto INSN_1849DB6CF
            endif

		    INSN_1849DB4E8:
		    local56[3] = local56

		    System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local56) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1849DB543:
		    local58 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1849DB556
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1849DB559
            endif

		    INSN_1849DB556:

		    INSN_1849DB559:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1849DB56D
            endif

		    if (local16 <= 10000)
                goto INSN_1849DB570
            endif

		    INSN_1849DB56D:
		    ulong local65 = 0

		    INSN_1849DB570:
		    ulong local67 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local65, local67, 10000, local68) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1849DB5B0:
		    return
		    throw new System.NullReferenceException()

		    INSN_1849DB5E9:

		    INSN_1849DB609:

		    INSN_1849DB629:

		    INSN_1849DB649:

		    INSN_1849DB669:

		    INSN_1849DB68F:

		    INSN_1849DB6AF:

		    INSN_1849DB6CF:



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
                goto INSN_1849DAC3E
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1849DABF3
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.Buff_Stacks = byte

		    INSN_1849DABF3:

		    if (boolean3 == False)
                goto INSN_1849DAC07
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1849DAC07:

		    if (boolean4 == False)
                goto INSN_1849DAC38
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1849DAC38:

		    INSN_1849DAC3E:

		    if (local3 == 0)
                goto INSN_1849DACAC
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1849DACAC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityCreator_Creator = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1849DACAC:

		    if (local3 == 0)
                goto INSN_1849DACEB
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1849DACEB
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_1849DACEB:

		    if (local3 == 0)
                goto INSN_1849DAD43
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_1849DAD43
            endif
		    ulong local42 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local42, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single2

		    INSN_1849DAD43:
		    return


