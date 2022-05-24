Type: Snapshot_gciigkhbj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gciigkhbj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 29 = 29
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 12) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_183642D6F
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183642D6F:

		    if (item == 0)
                goto INSN_18364313B
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_183642F30
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_183642DE0
            endif

		    if (local37 == 0)
                goto INSN_1836436DB
            endif

		    INSN_183642DE0:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183642E2F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1836436FB
            endif

		    INSN_183642E2F:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183642E7F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18364371B
            endif

		    INSN_183642E7F:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_183642ED0
            endif

		    if (40 == 0)
                goto INSN_18364373B
            endif

		    INSN_183642ED0:
		    local37[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_183642F30:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_183643105
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_183642FB8
            endif

		    if (local48 == 0)
                goto INSN_18364375B
            endif

		    INSN_183642FB8:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_183643007
            endif

		    if (local48 == 0)
                goto INSN_18364377B
            endif

		    INSN_183643007:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_183643054
            endif

		    if (local48 == 0)
                goto INSN_18364379B
            endif

		    INSN_183643054:
		    local48[2] = local48

		    if (40 == 0)
                goto INSN_1836430A5
            endif

		    if (40 == 0)
                goto INSN_1836437BB
            endif

		    INSN_1836430A5:
		    local48[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_183643105:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18364313B:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_183643236
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183643236
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_183643236:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local70 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_183643316
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local70 += 1

		System.Int32 length6 = .Length

		INSN_183643316:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_183643388
        endif
		ProjectM.Network.NetworkId castleFloorRoof_RoofEntity = this.CastleFloorRoof_RoofEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleFloorRoof_RoofEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_183643388:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1836433FA
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1836433FA:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18364346C
        endif
		ProjectM.Network.NetworkId castleRoomConnection_RoomEntity = this.CastleRoomConnection_RoomEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoomConnection_RoomEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18364346C:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean6 == False)
            goto INSN_183643506
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_183643506:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_18364359E
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18364359E:
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_183643610
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_183643610:
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean8) //(Boolean value)

		if (boolean8 == False)
            goto INSN_183643659
        endif

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_183643659:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1836436B4
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_1836436B4:
		return
		throw new System.NullReferenceException()

		INSN_1836436DB:

		INSN_1836436FB:

		INSN_18364371B:

		INSN_18364373B:

		INSN_18364375B:

		INSN_18364377B:

		INSN_18364379B:

		INSN_1836437BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gciigkhbj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 12) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1836424CC
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836424CC:

		    if (boolean3 == False)
                goto INSN_183642514
            endif
		    ulong local35 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local35, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local38 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local38, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local41 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local41, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_183642514:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if (local5 == 0)
            goto INSN_1836425FA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1836425FA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1836425FA:

		if ( == 0)
            goto INSN_1836426DA
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_1836426DA
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local61 += 1

		INSN_1836426DA:

		if ( == 0)
            goto INSN_18364274F
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18364274F
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleFloorRoof_RoofEntity = networkId4

		[instruction error - managed method being called is null]
		ulong local74 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_18364274F:
		ulong local75 = 0

		if ( == 0)
            goto INSN_1836427BD
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1836427BD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836427BD:

		if ( == 0)
            goto INSN_183642828
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183642828
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleRoomConnection_RoomEntity = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183642828:

		if ( == 0)
            goto INSN_18364283D
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_18364283D:

		if ( == 0)
            goto INSN_1836428E7
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_1836428BD
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836428BD:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_1836428E7:

		if ( == 0)
            goto INSN_18364293C
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		if (boolean14 == False)
            goto INSN_18364293C
        endif

		System.Single single = netBuffer.ReadFloat()
		this.Rotation_Value = single

		System.Single single2 = netBuffer.ReadFloat()
		this. = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		INSN_18364293C:

		if ( == 0)
            goto INSN_1836429A7
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		if (boolean15 == False)
            goto INSN_1836429A7
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836429A7:

		if ( == 0)
            goto INSN_1836429EF
        endif

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		if (boolean16 == False)
            goto INSN_1836429EF
        endif
		ulong local123 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local123, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int328

		INSN_1836429EF:

		if ( == 0)
            goto INSN_183642A34
        endif

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		if (boolean17 == False)
            goto INSN_183642A34
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Translation_Value = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.Translation_Value.y = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.Translation_Value.z = single7

		INSN_183642A34:
		return


