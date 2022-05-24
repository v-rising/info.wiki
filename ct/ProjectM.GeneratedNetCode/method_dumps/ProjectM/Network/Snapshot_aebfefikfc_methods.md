Type: Snapshot_aebfefikfc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aebfefikfc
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

		if (item != 0)
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1850585BE
            endif

		    netBuffer.Write()

		    INSN_1850585BE:

		    if (item == 0)
                goto INSN_18505860A
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_18505860A:
		endif
        

		if (item == 0)
            goto INSN_18505868D
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18505868D
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_18505868D:

		if (item == 0)
            goto INSN_1850586FE
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1850586FE
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1850586FE:

		if (item == 0)
            goto INSN_18505897A
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_18505897A
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local42 = 0

		if (local42 > lifeTime_Duration)
            goto INSN_18505876B
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_18505890D
        endif

		INSN_18505876B:
		System.Object[] local43 = new System.Object[4]

		if (local43 == 0)
            goto INSN_1850587BF
        endif

		if (local43 == 0)
            goto INSN_185058A87
        endif

		INSN_1850587BF:
		local43[0] = local43

		if (local43 == 0)
            goto INSN_185058812
        endif

		if (local43 == 0)
            goto INSN_185058AA7
        endif

		INSN_185058812:
		local43[1] = local43

		if (local43 == 0)
            goto INSN_185058862
        endif

		if (local43 == 0)
            goto INSN_185058AC7
        endif

		INSN_185058862:
		local43[2] = local43

		if (local43 == 0)
            goto INSN_1850588B2
        endif

		if (local43 == 0)
            goto INSN_185058AE7
        endif

		INSN_1850588B2:
		local43[3] = local43

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_18505890D:
		local45 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_185058920
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_185058923
        endif

		INSN_185058920:

		INSN_185058923:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_185058937
        endif

		if (local42 <= 10000)
            goto INSN_18505893A
        endif

		INSN_185058937:
		ulong local52 = 0

		INSN_18505893A:
		ulong local54 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local52, local54, 10000, local55) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18505897A:

		if ( == 0)
            goto INSN_1850589E5
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1850589E5
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_1850589E5:

		if ( == 0)
            goto INSN_185058A57
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_185058A57
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_185058A57:
		return
		throw new System.NullReferenceException()

		INSN_185058A87:

		INSN_185058AA7:

		INSN_185058AC7:

		INSN_185058AE7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aebfefikfc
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

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18505812D
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18505812D:

		    if (boolean3 == False)
                goto INSN_18505815E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_18505815E:
		endif
        

		if (local3 == 0)
            goto INSN_1850581DD
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1850581DD
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1850581DD:

		if (local3 == 0)
            goto INSN_185058224
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_185058224
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_185058224:

		if (local3 == 0)
            goto INSN_185058282
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_185058282
        endif
		ulong local38 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local38, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_185058282:

		if ( == 0)
            goto INSN_1850582D7
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1850582D7
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Rotation_Value = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		INSN_1850582D7:

		if ( == 0)
            goto INSN_185058347
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_185058347
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_185058347:
		return


