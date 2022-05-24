Type: Snapshot_ajchjhccfg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajchjhccfg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18321A349
            endif

		    netBuffer.Write()

		    INSN_18321A349:

		    if (item == 0)
                goto INSN_18321A395
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18321A395:
		endif
        

		if (item == 0)
            goto INSN_18321A418
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18321A418
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18321A418:

		if (item == 0)
            goto INSN_18321A491
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18321A491
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_18321A491:

		if (item == 0)
            goto INSN_18321A720
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18321A720
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local40 = 0

		if (local40 > lifeTime_Duration)
            goto INSN_18321A4FE
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18321A6A0
        endif

		INSN_18321A4FE:
		System.Object[] local41 = new System.Object[4]

		if (local41 == 0)
            goto INSN_18321A552
        endif

		if (local41 == 0)
            goto INSN_18321A734
        endif

		INSN_18321A552:
		local41[0] = local41

		if (local41 == 0)
            goto INSN_18321A5A5
        endif

		if (local41 == 0)
            goto INSN_18321A754
        endif

		INSN_18321A5A5:
		local41[1] = local41

		if (local41 == 0)
            goto INSN_18321A5F5
        endif

		if (local41 == 0)
            goto INSN_18321A774
        endif

		INSN_18321A5F5:
		local41[2] = local41

		if (local41 == 0)
            goto INSN_18321A645
        endif

		if (local41 == 0)
            goto INSN_18321A794
        endif

		INSN_18321A645:
		local41[3] = local41

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18321A6A0:
		local43 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18321A6B3
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_18321A6B6
        endif

		INSN_18321A6B3:

		INSN_18321A6B6:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18321A6CA
        endif

		if (local40 <= 10000)
            goto INSN_18321A6CD
        endif

		INSN_18321A6CA:
		ulong local50 = 0

		INSN_18321A6CD:
		ulong local52 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local50, local52, 10000, local53) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18321A720:
		return
		throw new System.NullReferenceException()

		INSN_18321A734:

		INSN_18321A754:

		INSN_18321A774:

		INSN_18321A794:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajchjhccfg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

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
                goto INSN_183219FB4
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183219FB4:

		    if (boolean3 == False)
                goto INSN_183219FE5
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_183219FE5:
		endif
        

		if (local3 == 0)
            goto INSN_18321A05D
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_18321A05D
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18321A05D:

		if (local3 == 0)
            goto INSN_18321A0B3
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18321A0B3
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_18321A0B3:

		if (local3 == 0)
            goto INSN_18321A114
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18321A114
        endif
		ulong local36 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local36, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_18321A114:
		return


