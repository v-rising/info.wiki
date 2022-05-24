Type: Snapshot_cjgbfhfgef


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjgbfhfgef
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 9 = 9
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

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_183765348
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183765348
            endif
		    Unity.Mathematics.int2 mapIconPosition_TilePosition = this.MapIconPosition_TilePosition
		    ulong local22 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local22, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 int322 = this.MapIconPosition_TilePosition.y
		    ulong local25 = 0

		    System.Int32 int323 = netBuffer.WriteRangedInteger(local25, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		    INSN_183765348:

		    if (item == 0)
                goto INSN_183765417
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int323) //(Boolean value)

		    netBuffer.Write(int323) //(Boolean value)

		    if (int323 == 0)
                goto INSN_1837653E2
            endif
		    ProjectM.Network.NetworkId mapIconTargetEntity_TargetEntity = this.MapIconTargetEntity_TargetEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, mapIconTargetEntity_TargetEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1837653E2:

		    if (int323 == 0)
                goto INSN_183765417
            endif
		    ProjectM.Network.NetworkId mapIconTargetEntity_TargetNetworkId = this.MapIconTargetEntity_TargetNetworkId

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, mapIconTargetEntity_TargetNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		    INSN_183765417:

		    if (item == 0)
                goto INSN_183765489
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183765489
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183765489:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjgbfhfgef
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

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_183764FC1
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183764FC1
            endif
		    ulong local18 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local18, 0x3200) //(Int32 min, Int32 max)
		    this.MapIconPosition_TilePosition = int32
		    ulong local21 = 0

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local21, 0x3200) //(Int32 min, Int32 max)
		    this.MapIconPosition_TilePosition.y = int322

		    INSN_183764FC1:

		    if (local3 == 0)
                goto INSN_183765071
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183765040
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.MapIconTargetEntity_TargetEntity = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183765040:

		    if (boolean4 == False)
                goto INSN_183765071
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.MapIconTargetEntity_TargetNetworkId = networkId3

		    INSN_183765071:

		    if (local3 == 0)
                goto INSN_1837650DB
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1837650DB
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837650DB:
		    return


