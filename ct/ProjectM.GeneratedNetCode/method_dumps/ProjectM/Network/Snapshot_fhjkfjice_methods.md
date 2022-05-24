Type: Snapshot_fhjkfjice


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fhjkfjice
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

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
		    ulong local21 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local21 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    if ( == 0)
                goto INSN_184DC07FC
            endif

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local29 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_184DC07FC
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local29 += 1

		    System.Int32 length6 = .Length

		    INSN_184DC07FC:

		    if ( == 0)
                goto INSN_184DC0934
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    netBuffer.Write(length6) //(Boolean value)

		    netBuffer.Write(length6) //(Boolean value)

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_184DC08A3
            endif

		    netBuffer.Write()

		    INSN_184DC08A3:

		    if (length6 == 0)
                goto INSN_184DC08CA
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_184DC08CA:

		    if (length6 == 0)
                goto INSN_184DC08EB
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184DC08EB:

		    if (length6 == 0)
                goto INSN_184DC0924
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_184DC0924:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		    INSN_184DC0934:

		    if ( == 0)
                goto INSN_184DC09BF
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_184DC09BF
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184DC09BF:

		    if ( == 0)
                goto INSN_184DC0A10
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_184DC0A10
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_184DC0A10:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fhjkfjice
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
                goto INSN_184DC02E9
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_184DC02E9
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_184DC02E9:

		    if ( == 0)
                goto INSN_184DC03CF
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_184DC0341
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single

		    INSN_184DC0341:

		    if (boolean2 == False)
                goto INSN_184DC0366
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_184DC0366:

		    if (boolean3 == False)
                goto INSN_184DC0380
            endif
		    ulong local50 = 0
		    System.Int32 3 = 3

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local50, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int325

		    INSN_184DC0380:

		    if (boolean4 == False)
                goto INSN_184DC03C1
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant70

		    INSN_184DC03C1:

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean5

		    INSN_184DC03CF:

		    if ( == 0)
                goto INSN_184DC044C
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184DC044C
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DC044C:

		    if ( == 0)
                goto INSN_184DC048A
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_184DC048A
            endif
		    ulong local66 = 0

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local66, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int326

		    INSN_184DC048A:
		    return


