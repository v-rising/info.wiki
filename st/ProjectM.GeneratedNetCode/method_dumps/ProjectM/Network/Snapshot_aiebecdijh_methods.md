Type: Snapshot_aiebecdijh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aiebecdijh
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)
		        ulong local16 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local16, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		          = this.
		        ulong local18 = 0

		        System.Int32 int322 = netBuffer.WriteRangedInteger(local18, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		    endif
            

		    if (item == 0)
                goto INSN_1835D8CDB
            endif
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1835D8CA6
            endif
		    ProjectM.Network.NetworkId mapIconTargetEntity_TargetEntity = this.MapIconTargetEntity_TargetEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, mapIconTargetEntity_TargetEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835D8CA6:

		    if (item == 0)
                goto INSN_1835D8CDB
            endif
		    ProjectM.Network.NetworkId mapIconTargetEntity_TargetNetworkId = this.MapIconTargetEntity_TargetNetworkId

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, mapIconTargetEntity_TargetNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		    INSN_1835D8CDB:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aiebecdijh
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local12 = 0

		        System.Int32 int32 = netBuffer.ReadRangedInteger(local12, 0x3200) //(Int32 min, Int32 max)
		        this.MapIconPosition_TilePosition = int32
		        ulong local15 = 0

		        System.Int32 int322 = netBuffer.ReadRangedInteger(local15, 0x3200) //(Int32 min, Int32 max)
		        this. = int322
		    endif
            

		    if (local3 == 0)
                goto INSN_1835D8A4E
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1835D8A18
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.MapIconTargetEntity_TargetEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835D8A18:

		    if (boolean3 == False)
                goto INSN_1835D8A4E
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.MapIconTargetEntity_TargetNetworkId = networkId2

		    INSN_1835D8A4E:
		    return


