Type: Snapshot_kbfkbbehd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kbfkbbehd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 28 = 28
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 11) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local27 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local27 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    if ( == 0)
                goto INSN_1837391C5
            endif

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local35 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_1837391C5
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local35 += 1

		    System.Int32 length6 = .Length

		    INSN_1837391C5:

		    if ( == 0)
                goto INSN_183739235
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_183739235
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183739235:

		    if ( == 0)
                goto INSN_1837392A7
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_1837392A7
            endif
		    ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_1837392A7:

		    if ( == 0)
                goto INSN_183739319
            endif
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_183739319
            endif
		    ProjectM.Network.NetworkId castleRoomConnection_RoomEntity = this.CastleRoomConnection_RoomEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoomConnection_RoomEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_183739319:

		    if ( == 0)
                goto INSN_183739354
            endif
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_183739354
            endif

		    netBuffer.Write(boolean5) //(Double source)

		    INSN_183739354:

		    if ( == 0)
                goto INSN_183739369
            endif
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		    INSN_183739369:

		    if ( == 0)
                goto INSN_18373941B
            endif
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean5) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_1837393EE
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean6 = .TryAdd()

		    INSN_1837393EE:
		    System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		    netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		    System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		    netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		    System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		    netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		    INSN_18373941B:

		    if ( == 0)
                goto INSN_183739550
            endif
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean6) //(Boolean value)

		    netBuffer.Write(boolean6) //(Boolean value)

		    netBuffer.Write(boolean6) //(Boolean value)

		    netBuffer.Write(boolean6) //(Boolean value)

		    if (boolean6 == False)
                goto INSN_1837394C3
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_1837394C3:

		    if (boolean6 == False)
                goto INSN_1837394E8
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_1837394E8:

		    if (boolean6 == False)
                goto INSN_183739509
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183739509:

		    if (boolean6 == False)
                goto INSN_183739541
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_183739541:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		    INSN_183739550:

		    if ( == 0)
                goto INSN_1837395DA
            endif
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1837395DA
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean7 = .TryAdd()

		    INSN_1837395DA:

		    if ( == 0)
                goto INSN_18373962B
            endif
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean7) //(Boolean value)

		    if (boolean7 == False)
                goto INSN_18373962B
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_18373962B:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kbfkbbehd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 11) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
                goto INSN_1837389F9
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_1837389F9
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_1837389F9:

		    if ( == 0)
                goto INSN_183738A69
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_183738A69
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleFloorRoof_RoofEntity = networkId3

		    [instruction error - managed method being called is null]
		    ulong local47 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183738A69:
		    ulong local48 = 0

		    if ( == 0)
                goto INSN_183738AD8
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183738AD8
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183738AD8:

		    if ( == 0)
                goto INSN_183738B44
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183738B44
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleRoomConnection_RoomEntity = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183738B44:

		    if ( == 0)
                goto INSN_183738B69
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_183738B69
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183738B69:

		    if ( == 0)
                goto INSN_183738B7E
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean5

		    INSN_183738B7E:

		    if ( == 0)
                goto INSN_183738C29
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean7

		    if (boolean6 == False)
                goto INSN_183738BFF
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId6

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183738BFF:

		    System.Boolean boolean8 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean8

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean9

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean10

		    INSN_183738C29:

		    if ( == 0)
                goto INSN_183738D0B
            endif

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    if (boolean11 == False)
                goto INSN_183738C7D
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single

		    INSN_183738C7D:

		    if (boolean12 == False)
                goto INSN_183738CA2
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_183738CA2:

		    if (boolean13 == False)
                goto INSN_183738CBC
            endif
		    ulong local96 = 0
		    System.Int32 3 = 3

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local96, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int325

		    INSN_183738CBC:

		    if (boolean14 == False)
                goto INSN_183738CFD
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant120

		    INSN_183738CFD:

		    System.Boolean boolean15 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean15

		    INSN_183738D0B:

		    if ( == 0)
                goto INSN_183738D84
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean16 == False)
                goto INSN_183738D84
            endif

		    ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId7

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183738D84:

		    if ( == 0)
                goto INSN_183738DC7
            endif

		    System.Boolean boolean17 = netBuffer.ReadBoolean()

		    if (boolean17 == False)
                goto INSN_183738DC7
            endif
		    ulong local111 = 0

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local111, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int326

		    INSN_183738DC7:
		    return


