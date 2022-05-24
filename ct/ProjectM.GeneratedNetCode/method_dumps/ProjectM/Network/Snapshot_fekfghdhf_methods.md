Type: Snapshot_fekfghdhf


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fekfghdhf
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 28 = 28
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 9) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184DB9278
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184DB9278:

		    if (item == 0)
                goto INSN_184DB9646
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184DB943A
            endif
		    System.Object[] local33 = new System.Object[4]

		    if (local33 == 0)
                goto INSN_184DB92EA
            endif

		    if (local33 == 0)
                goto INSN_184DB9ABE
            endif

		    INSN_184DB92EA:
		    local33[0] = local33
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184DB9339
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184DB9ADE
            endif

		    INSN_184DB9339:
		    local33[1] = castleAreaConnection_ChunkId2
		    ulong local36 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184DB9389
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184DB9AFE
            endif

		    INSN_184DB9389:
		    local33[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184DB93DA
            endif

		    if (40 == 0)
                goto INSN_184DB9B1E
            endif

		    INSN_184DB93DA:
		    local33[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184DB943A:
		    ulong local41 = 0
		    ulong local42 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local42, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184DB9610
            endif
		    System.Object[] local44 = new System.Object[4]

		    if (local44 == 0)
                goto INSN_184DB94C3
            endif

		    if (local44 == 0)
                goto INSN_184DB9B3E
            endif

		    INSN_184DB94C3:
		    local44[0] = local44
		      = this.

		    if (local44 == 0)
                goto INSN_184DB9512
            endif

		    if (local44 == 0)
                goto INSN_184DB9B5E
            endif

		    INSN_184DB9512:
		    local44[1] = local44

		    if (local44 == 0)
                goto INSN_184DB955F
            endif

		    if (local44 == 0)
                goto INSN_184DB9B7E
            endif

		    INSN_184DB955F:
		    local44[2] = local44

		    if (40 == 0)
                goto INSN_184DB95B0
            endif

		    if (40 == 0)
                goto INSN_184DB9B9E
            endif

		    INSN_184DB95B0:
		    local44[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184DB9610:
		    ulong local49 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local49, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184DB9646:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184DB972F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local58 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184DB972F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local58 += 1

		System.Int32 length3 = .Length

		INSN_184DB972F:

		if ( == 0)
            goto INSN_184DB97A2
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184DB97A2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184DB97A2:

		if ( == 0)
            goto INSN_184DB97DD
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184DB97DD
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_184DB97DD:

		if ( == 0)
            goto INSN_184DB97F2
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184DB97F2:

		if ( == 0)
            goto INSN_184DB98A5
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184DB9878
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184DB9878:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184DB98A5:

		if ( == 0)
            goto INSN_184DB99DB
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184DB994D
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184DB994D:

		if (boolean4 == False)
            goto INSN_184DB9972
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184DB9972:

		if (boolean4 == False)
            goto INSN_184DB9993
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184DB9993:

		if (boolean4 == False)
            goto INSN_184DB99CC
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184DB99CC:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_184DB99DB:

		if ( == 0)
            goto INSN_184DB9A4E
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184DB9A4E
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184DB9A4E:

		if ( == 0)
            goto INSN_184DB9A97
        endif
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184DB9A97
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184DB9A97:
		return
		throw new System.NullReferenceException()

		INSN_184DB9ABE:

		INSN_184DB9ADE:

		INSN_184DB9AFE:

		INSN_184DB9B1E:

		INSN_184DB9B3E:

		INSN_184DB9B5E:

		INSN_184DB9B7E:

		INSN_184DB9B9E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fekfghdhf
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 9) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184DB8B60
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DB8B60:

		    if (boolean3 == False)
                goto INSN_184DB8BA6
            endif
		    ulong local32 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local32, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local35 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local35, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local38 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local38, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184DB8BA6:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_184DB8C8C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184DB8C8C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_184DB8C8C:

		if ( == 0)
            goto INSN_184DB8D04
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184DB8D04
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184DB8D04:

		if ( == 0)
            goto INSN_184DB8D29
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184DB8D29
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184DB8D29:

		if ( == 0)
            goto INSN_184DB8D3E
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184DB8D3E:

		if ( == 0)
            goto INSN_184DB8DED
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184DB8DC3
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184DB8DC3:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_184DB8DED:

		if ( == 0)
            goto INSN_184DB8ECF
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		if (boolean13 == False)
            goto INSN_184DB8E41
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_184DB8E41:

		if (boolean14 == False)
            goto INSN_184DB8E66
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_184DB8E66:

		if (boolean15 == False)
            goto INSN_184DB8E80
        endif
		ulong local95 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local95, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_184DB8E80:

		if (boolean16 == False)
            goto INSN_184DB8EC1
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant97

		INSN_184DB8EC1:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_184DB8ECF:

		if ( == 0)
            goto INSN_184DB8F4C
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_184DB8F4C
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184DB8F4C:

		if ( == 0)
            goto INSN_184DB8F8A
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184DB8F8A
        endif
		ulong local111 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local111, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_184DB8F8A:
		return


