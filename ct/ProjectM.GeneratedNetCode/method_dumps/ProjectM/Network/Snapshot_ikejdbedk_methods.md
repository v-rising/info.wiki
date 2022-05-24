Type: Snapshot_ikejdbedk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikejdbedk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local20 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local20 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    if ( == 0)
                goto INSN_184EC397D
            endif

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local28 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_184EC397D
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local28 += 1

		    System.Int32 length6 = .Length

		    INSN_184EC397D:

		    if (item == 0)
                goto INSN_184EC39EA
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_184EC39EA
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184EC39EA:

		    if ( == 0)
                goto INSN_184EC3A33
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_184EC3A33
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184EC3A33:

		    if ( == 0)
                goto INSN_184EC3A91
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    length6 = int32

		    netBuffer.Write(int32) //(Boolean value)

		    if (length6 == 0)
                goto INSN_184EC3A91
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184EC3A91:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikejdbedk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (local5 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		    if (int32 > 0)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int322 = buffer_CastleBuildingAttachedChildrenBuffer.Add()
		        local6 += 1
		    endif
            

		    if ( == 0)
                goto INSN_184EC3529
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_184EC3529
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_184EC3529:

		    if ( == 0)
                goto INSN_184EC359E
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_184EC359E
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.Rotation_Value = single

		    System.Single single2 = netBuffer.ReadFloat()
		    this. = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    INSN_184EC359E:

		    if ( == 0)
                goto INSN_184EC35CA
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184EC35CA
            endif
		    ulong local48 = 0

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local48, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int325

		    INSN_184EC35CA:

		    if ( == 0)
                goto INSN_184EC360F
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184EC360F
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.Translation_Value = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single7

		    INSN_184EC360F:
		    return


