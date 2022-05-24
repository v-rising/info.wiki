Type: Snapshot_ceecjebgfd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ceecjebgfd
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

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184331F87
            endif

		    netBuffer.Write()

		    INSN_184331F87:

		    if (item == 0)
                goto INSN_184331FD3
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184331FD3:
		endif
        
		ulong local27 = 0

		if (item == 0)
            goto INSN_184332251
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184332251
        endif
		System.Single deathPvPTimer_ExtraTime_FirstStack = this.DeathPvPTimer_ExtraTime_FirstStack

		if (local27 > deathPvPTimer_ExtraTime_FirstStack)
            goto INSN_184332040
        endif

		if (deathPvPTimer_ExtraTime_FirstStack <= 1000)
            goto INSN_1843321E2
        endif

		INSN_184332040:
		System.Object[] local31 = new System.Object[4]

		if (local31 == 0)
            goto INSN_184332094
        endif

		if (local31 == 0)
            goto INSN_1843325CA
        endif

		INSN_184332094:
		local31[0] = local31

		if (local31 == 0)
            goto INSN_1843320E7
        endif

		if (local31 == 0)
            goto INSN_1843325EA
        endif

		INSN_1843320E7:
		local31[1] = local31

		if (local31 == 0)
            goto INSN_184332137
        endif

		if (local31 == 0)
            goto INSN_18433260A
        endif

		INSN_184332137:
		local31[2] = local31

		if (local31 == 0)
            goto INSN_184332187
        endif

		if (local31 == 0)
            goto INSN_18433262A
        endif

		INSN_184332187:
		local31[3] = local31

		System.String string = System.String.Format("Synced Float '(float)DeathPvPTimer_ExtraTime_FirstStack' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local31) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single deathPvPTimer_ExtraTime_FirstStack2 = this.DeathPvPTimer_ExtraTime_FirstStack

		INSN_1843321E2:
		local33 = deathPvPTimer_ExtraTime_FirstStack2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1843321F6
        endif

		if (deathPvPTimer_ExtraTime_FirstStack2 <= 1000)
            goto INSN_1843321FA
        endif

		INSN_1843321F6:

		INSN_1843321FA:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18433220D
        endif

		if (local27 <= 1000)
            goto INSN_184332210
        endif

		INSN_18433220D:
		ulong local40 = 0

		INSN_184332210:
		ulong local42 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local40, local42, 1000, local43) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184332251:

		if (item == 0)
            goto INSN_1843322C2
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1843322C2
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1843322C2:

		if ( == 0)
            goto INSN_184332334
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184332334
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184332334:

		if ( == 0)
            goto INSN_184332595
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184332595
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local27 > lifeTime_Duration)
            goto INSN_184332384
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184332526
        endif

		INSN_184332384:
		System.Object[] local58 = new System.Object[4]

		if (local58 == 0)
            goto INSN_1843323D8
        endif

		if (local58 == 0)
            goto INSN_18433264A
        endif

		INSN_1843323D8:
		local58[0] = local58

		if (local58 == 0)
            goto INSN_18433242B
        endif

		if (local58 == 0)
            goto INSN_184332670
        endif

		INSN_18433242B:
		local58[1] = local58

		if (local58 == 0)
            goto INSN_18433247B
        endif

		if (local58 == 0)
            goto INSN_184332690
        endif

		INSN_18433247B:
		local58[2] = local58

		if (local58 == 0)
            goto INSN_1843324CB
        endif

		if (local58 == 0)
            goto INSN_1843326B0
        endif

		INSN_1843324CB:
		local58[3] = local58

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184332526:
		local60 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18433253A
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18433253E
        endif

		INSN_18433253A:

		INSN_18433253E:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184332551
        endif

		if (local27 <= 10000)
            goto INSN_184332554
        endif

		INSN_184332551:
		ulong local67 = 0

		INSN_184332554:
		ulong local69 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local67, local69, 10000, local70) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184332595:
		return
		throw new System.NullReferenceException()

		INSN_1843325CA:

		INSN_1843325EA:

		INSN_18433260A:

		INSN_18433262A:

		INSN_18433264A:

		INSN_184332670:

		INSN_184332690:

		INSN_1843326B0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ceecjebgfd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local4 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local4, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184331B5F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184331B5F:

		    if (boolean3 == False)
                goto INSN_184331B90
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184331B90:
		endif
        

		if (local3 == 0)
            goto INSN_184331BF6
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184331BF6
        endif
		ulong local26 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local26, 1000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.DeathPvPTimer_ExtraTime_FirstStack = single

		INSN_184331BF6:

		if (local3 == 0)
            goto INSN_184331C69
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184331C69
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184331C69:

		if (local3 == 0)
            goto INSN_184331CC5
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184331CC5
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184331CC5:

		if ( == 0)
            goto INSN_184331D20
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184331D20
        endif
		ulong local42 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local42, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single2

		INSN_184331D20:
		return


