Type: Snapshot_iddeebfkg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_iddeebfkg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
                goto INSN_183C905AC
            endif

		    netBuffer.Write()

		    INSN_183C905AC:

		    if (item == 0)
                goto INSN_183C905F8
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_183C905F8:
		endif
        

		if (item == 0)
            goto INSN_183C90679
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_183C90679
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_183C90679:

		if (item == 0)
            goto INSN_183C906EB
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183C906EB
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183C906EB:

		if (item == 0)
            goto INSN_183C907B3
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183C9076E
        endif

		netBuffer.Write()
		System.Single single = this.SpawnSleepingBuff_Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.SpawnSleepingBuff_Position.z

		netBuffer.Write(single2) //(Single source)

		INSN_183C9076E:

		if (boolean == False)
            goto INSN_183C907B3
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_183C907B3:

		if (item == 0)
            goto INSN_183C90825
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183C90825
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_183C90825:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_iddeebfkg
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

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_183C90168
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183C90168:

		    if (boolean3 == False)
                goto INSN_183C90199
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_183C90199:
		endif
        

		if (local3 == 0)
            goto INSN_183C90218
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183C90218
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C90218:

		if (local3 == 0)
            goto INSN_183C9025F
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183C9025F
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_183C9025F:

		if (local3 == 0)
            goto INSN_183C90300
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183C902BB
        endif

		System.Single single = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Position = single

		System.Single single2 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Position.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Position.z = single3

		INSN_183C902BB:

		if (boolean7 == False)
            goto INSN_183C90300
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Rotation = single4

		System.Single single5 = netBuffer.ReadFloat()
		this. = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		INSN_183C90300:

		if ( == 0)
            goto INSN_183C90370
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_183C90370
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C90370:
		return


