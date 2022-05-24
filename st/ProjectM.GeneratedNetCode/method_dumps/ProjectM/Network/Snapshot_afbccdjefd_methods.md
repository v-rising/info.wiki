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
                goto INSN_183921AC5
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local34 += 1

		    System.Int32 length6 = .Length

		    INSN_183921AC5:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_183921B35
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183921B35:
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_183921BCF
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_183921BCF:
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
                goto INSN_183921C35
            endif

		    netBuffer.Write()

		    INSN_183921C35:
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
                goto INSN_183921CDD
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_183921CDD:

		    if (boolean4 == False)
                goto INSN_183921D02
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_183921D02:

		    if (boolean4 == False)
                goto INSN_183921D23
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183921D23:

		    if (boolean4 == False)
                goto INSN_183921D5B
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_183921D5B:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_183921DE4
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_183921DE4:
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_183921E2D
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_183921E2D:
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_183922035
            endif
		    System.Int32 unitLevel_Level = this.UnitLevel_Level

		    if (unitLevel_Level <= 200)
                goto INSN_183922012
            endif
		    System.Object[] local100 = new System.Object[4]

		    if (local100 == 0)
                goto INSN_183921ECA
            endif

		    if (local100 == 0)
                goto INSN_18392205A
            endif

		    INSN_183921ECA:
		    local100[0] = local100
		    System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		    if (unitLevel_Level2 == 0)
                goto INSN_183921F19
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18392207A
            endif

		    INSN_183921F19:
		    local100[1] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_183921F69
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_18392209A
            endif

		    INSN_183921F69:
		    local100[2] = unitLevel_Level2

		    if (unitLevel_Level2 == 0)
                goto INSN_183921FB6
            endif

		    if (unitLevel_Level2 == 0)
                goto INSN_1839220BA
            endif

		    INSN_183921FB6:
		    local100[3] = unitLevel_Level2

		    System.String string = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local100) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		    INSN_183922012:
		    ulong local109 = 0

		    System.Int32 int323 = netBuffer.WriteRangedInteger(local109, 200, 200) //(Int32 min, Int32 max, Int32 value)

		    INSN_183922035:
		    return
		    throw new System.NullReferenceException()

		    INSN_18392205A:

		    INSN_18392207A:

		    INSN_18392209A:

		    INSN_1839220BA:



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
                goto INSN_183921369
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_183921369
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_183921369:

		    if ( == 0)
                goto INSN_1839213DD
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_1839213DD
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1839213DD:

		    if ( == 0)
                goto INSN_1839213F2
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean2

		    INSN_1839213F2:

		    if ( == 0)
                goto INSN_1839214A1
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean4

		    if (boolean3 == False)
                goto INSN_183921477
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183921477:

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean5

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean6

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean7

		    INSN_1839214A1:

		    if ( == 0)
                goto INSN_1839214E0
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    if (boolean8 == False)
                goto INSN_1839214E0
            endif

		    System.Int32 int325 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int325.
		    this.FactionReference_FactionGuid._Identifier = int325

		    INSN_1839214E0:

		    if ( == 0)
                goto INSN_1839215C2
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    if (boolean9 == False)
                goto INSN_183921534
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single

		    INSN_183921534:

		    if (boolean10 == False)
                goto INSN_183921559
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		    INSN_183921559:

		    if (boolean11 == False)
                goto INSN_183921573
            endif
		    ulong local84 = 0
		    System.Int32 3 = 3

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local84, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		    INSN_183921573:

		    if (boolean12 == False)
                goto INSN_1839215B4
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant102

		    INSN_1839215B4:

		    System.Boolean boolean13 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean13

		    INSN_1839215C2:

		    if ( == 0)
                goto INSN_18392163F
            endif

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    if (boolean14 == False)
                goto INSN_18392163F
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18392163F:

		    if ( == 0)
                goto INSN_18392167D
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    if (boolean15 == False)
                goto INSN_18392167D
            endif
		    ulong local100 = 0

		    System.Int32 int327 = netBuffer.ReadRangedInteger(local100, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int327

		    INSN_18392167D:

		    if ( == 0)
                goto INSN_1839216A9
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean16 == False)
                goto INSN_1839216A9
            endif
		    ulong local105 = 0

		    System.Int32 int328 = netBuffer.ReadRangedInteger(local105, 200) //(Int32 min, Int32 max)
		    this.UnitLevel_Level = int328

		    INSN_1839216A9:
		    return


