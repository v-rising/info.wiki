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
                goto INSN_1849D7279
            endif

		    netBuffer.Write()

		    INSN_1849D7279:

		    if (item == 0)
                goto INSN_1849D72C5
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1849D72C5:
		endif
        

		if (item == 0)
            goto INSN_1849D7348
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1849D7348
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1849D7348:

		if (item == 0)
            goto INSN_1849D73C1
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1849D73C1
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1849D73C1:

		if (item == 0)
            goto INSN_1849D7650
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1849D7650
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local40 = 0

		if (local40 > lifeTime_Duration)
            goto INSN_1849D742E
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1849D75D0
        endif

		INSN_1849D742E:
		System.Object[] local41 = new System.Object[4]

		if (local41 == 0)
            goto INSN_1849D7482
        endif

		if (local41 == 0)
            goto INSN_1849D7664
        endif

		INSN_1849D7482:
		local41[0] = local41

		if (local41 == 0)
            goto INSN_1849D74D5
        endif

		if (local41 == 0)
            goto INSN_1849D7684
        endif

		INSN_1849D74D5:
		local41[1] = local41

		if (local41 == 0)
            goto INSN_1849D7525
        endif

		if (local41 == 0)
            goto INSN_1849D76A4
        endif

		INSN_1849D7525:
		local41[2] = local41

		if (local41 == 0)
            goto INSN_1849D7575
        endif

		if (local41 == 0)
            goto INSN_1849D76C4
        endif

		INSN_1849D7575:
		local41[3] = local41

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_1849D75D0:
		local43 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1849D75E3
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_1849D75E6
        endif

		INSN_1849D75E3:

		INSN_1849D75E6:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1849D75FA
        endif

		if (local40 <= 10000)
            goto INSN_1849D75FD
        endif

		INSN_1849D75FA:
		ulong local50 = 0

		INSN_1849D75FD:
		ulong local52 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local50, local52, 10000, local53) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1849D7650:
		return
		throw new System.NullReferenceException()

		INSN_1849D7664:

		INSN_1849D7684:

		INSN_1849D76A4:

		INSN_1849D76C4:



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
                goto INSN_1849D6EE4
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1849D6EE4:

		    if (boolean3 == False)
                goto INSN_1849D6F15
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1849D6F15:
		endif
        

		if (local3 == 0)
            goto INSN_1849D6F8D
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1849D6F8D
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849D6F8D:

		if (local3 == 0)
            goto INSN_1849D6FE3
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1849D6FE3
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1849D6FE3:

		if (local3 == 0)
            goto INSN_1849D7044
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1849D7044
        endif
		ulong local36 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local36, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_1849D7044:
		return


