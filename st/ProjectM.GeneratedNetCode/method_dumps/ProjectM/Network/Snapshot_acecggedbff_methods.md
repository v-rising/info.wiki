Type: Snapshot_acecggedbff


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acecggedbff
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 10 = 10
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
		        ulong local18 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local18, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		          = this.
		        ulong local20 = 0

		        System.Int32 int322 = netBuffer.WriteRangedInteger(local20, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		    endif
            

		    if (item == 0)
                goto INSN_1837FA096
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837FA061
            endif
		    ProjectM.Network.NetworkId mapIconTargetEntity_TargetEntity = this.MapIconTargetEntity_TargetEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, mapIconTargetEntity_TargetEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1837FA061:

		    if (item == 0)
                goto INSN_1837FA096
            endif
		    ProjectM.Network.NetworkId mapIconTargetEntity_TargetNetworkId = this.MapIconTargetEntity_TargetNetworkId

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, mapIconTargetEntity_TargetNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		    INSN_1837FA096:

		    if (item == 0)
                goto INSN_1837FA108
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1837FA108
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1837FA108:

		    if (item == 0)
                goto INSN_1837FA172
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_1837FA163
            endif
		    ProjectM.Network.NetworkId waypointMapIcon_TargetNetworkId = this.WaypointMapIcon_TargetNetworkId

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, waypointMapIcon_TargetNetworkId) //(NetBufferOut& netBuffer, NetworkId networkId)

		    INSN_1837FA163:
		    System.Boolean waypointMapIcon_Unlocked = this.WaypointMapIcon_Unlocked

		    netBuffer.Write(waypointMapIcon_Unlocked) //(Boolean value)

		    INSN_1837FA172:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acecggedbff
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
		        ulong local14 = 0

		        System.Int32 int32 = netBuffer.ReadRangedInteger(local14, 0x3200) //(Int32 min, Int32 max)
		        this.MapIconPosition_TilePosition = int32
		        ulong local17 = 0

		        System.Int32 int322 = netBuffer.ReadRangedInteger(local17, 0x3200) //(Int32 min, Int32 max)
		        this. = int322
		    endif
            

		    if (local3 == 0)
                goto INSN_1837F9D13
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1837F9CDD
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.MapIconTargetEntity_TargetEntity = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837F9CDD:

		    if (boolean3 == False)
                goto INSN_1837F9D13
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.MapIconTargetEntity_TargetNetworkId = networkId2

		    INSN_1837F9D13:

		    if (local3 == 0)
                goto INSN_1837F9D86
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1837F9D86
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837F9D86:

		    if (local3 == 0)
                goto INSN_1837F9DEA
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1837F9DDC
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.WaypointMapIcon_TargetNetworkId = networkId4

		    INSN_1837F9DDC:

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.WaypointMapIcon_Unlocked = boolean6

		    INSN_1837F9DEA:
		    return


