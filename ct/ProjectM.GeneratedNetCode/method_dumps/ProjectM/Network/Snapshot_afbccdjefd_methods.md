Type: Snapshot_afbccdjefd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afbccdjefd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 26 = 26
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 10) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local26 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local26 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local34 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_18505AE55
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local34 += 1

		    System.Int32 length6 = .Length

		    INSN_18505AE55:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_18505AEC5
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_18505AEC5:
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_18505AF5F
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_18505AF5F:
		    System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		    netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		    System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		    netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		    System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		    netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_18505AFC5
            endif

		    netBuffer.Write()

		    INSN_18505AFC5:
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_18505B06D
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_18505B06D:

		    if (boolean4 == False)
                goto INSN_18505B092
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_18505B092:

		    if (boolean4 == False)
                goto INSN_18505B0B3
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_18505B0B3:

		    if (boolean4 == False)
                goto INSN_18505B0EB
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_18505B0EB:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_18505B174
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_18505B174:
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_18505B1BD
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_18505B1BD:
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_18505B3C5
            endif
		    System.Int32 unitLevel_Level = this.UnitLevel_Level

		    if (unitLevel_Level <= 200)
                goto INSN_18505B3A2
            endif
		    System.Object[] local100 = new System.Object[4]

		    if (local100 == 0)
                goto INSN_18505B25A
            endif

		    if (local100 == 0)
                goto INSN_18505B3EA
            endif

		    INSN_18505B25A:
		    local100[0] = local100
		    System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		    if (unitLevel_Level2 == 0)
                goto INSN_18505B2A9
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18505B40A
            endif

		    INSN_18505B2A9:
		    local100[1] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_18505B2F9
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18505B42A
            endif

		    INSN_18505B2F9:
		    local100[2] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_18505B346
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18505B44A
            endif

		    INSN_18505B346:
		    local100[3] = unitLevel_Level2

		    System.String string = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local100) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		    INSN_18505B3A2:
		    ulong local109 = 0

		    System.Int32 int323 = netBuffer.WriteRangedInteger(local109, 200, 200) //(Int32 min, Int32 max, Int32 value)

		    INSN_18505B3C5:
		    return
		    throw new System.NullReferenceException()

		    INSN_18505B3EA:

		    INSN_18505B40A:

		    INSN_18505B42A:

		    INSN_18505B44A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afbccdjefd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 10) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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
                goto INSN_18505A6F9
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_18505A6F9
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_18505A6F9:

		    if ( == 0)
                goto INSN_18505A76D
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_18505A76D
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18505A76D:

		    if ( == 0)
                goto INSN_18505A782
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean2

		    INSN_18505A782:

		    if ( == 0)
                goto INSN_18505A831
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean4

		    if (boolean3 == False)
                goto INSN_18505A807
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18505A807:

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean5

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean6

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean7

		    INSN_18505A831:

		    if ( == 0)
                goto INSN_18505A870
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_18505A870
            endif

		    System.Int32 int325 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int325.
		    this.FactionReference_FactionGuid._Identifier = int325

		    INSN_18505A870:

		    if ( == 0)
                goto INSN_18505A952
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    if (boolean9 == False)
                goto INSN_18505A8C4
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single

		    INSN_18505A8C4:

		    if (boolean10 == False)
                goto INSN_18505A8E9
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_18505A8E9:

		    if (boolean11 == False)
                goto INSN_18505A903
            endif
		    ulong local84 = 0
		    System.Int32 3 = 3

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local84, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		    INSN_18505A903:

		    if (boolean12 == False)
                goto INSN_18505A944
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant102

		    INSN_18505A944:

		    System.Boolean boolean13 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean13

		    INSN_18505A952:

		    if ( == 0)
                goto INSN_18505A9CF
            endif

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    if (boolean14 == False)
                goto INSN_18505A9CF
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18505A9CF:

		    if ( == 0)
                goto INSN_18505AA0D
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    if (boolean15 == False)
                goto INSN_18505AA0D
            endif
		    ulong local100 = 0

		    System.Int32 int327 = netBuffer.ReadRangedInteger(local100, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int327

		    INSN_18505AA0D:

		    if ( == 0)
                goto INSN_18505AA39
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean16 == False)
                goto INSN_18505AA39
            endif
		    ulong local105 = 0

		    System.Int32 int328 = netBuffer.ReadRangedInteger(local105, 200) //(Int32 min, Int32 max)
		    this.UnitLevel_Level = int328

		    INSN_18505AA39:
		    return


