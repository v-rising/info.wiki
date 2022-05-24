Type: Snapshot_acfkidjgddc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfkidjgddc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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

		    netBuffer.Write()

		    if (item != 0)
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184F01945
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F01945
            endif
		    System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		    netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		    INSN_184F01945:

		    if (item == 0)
                goto INSN_184F019B7
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F019B7
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F019B7:

		    if (item == 0)
                goto INSN_184F01A12
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184F01A12
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184F01A12:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfkidjgddc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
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

		    if (boolean != False)

		        System.Int32 int32 = netBuffer.ReadInt32()

		        [instruction error - managed method being called is null]
		          = int32.
		        this. = 0
		    endif
            

		    if (local3 == 0)
                goto INSN_184F016B0
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184F016B0
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.HybridModelSeed_Seed = byte

		    INSN_184F016B0:

		    if (local3 == 0)
                goto INSN_184F0171E
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184F0171E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F0171E:

		    if (local3 == 0)
                goto INSN_184F0175E
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184F0175E
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.Translation_Value = single

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single3

		    INSN_184F0175E:
		    return


