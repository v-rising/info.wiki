Type: Snapshot_kjghhffif


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kjghhffif
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 23 = 23
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 8) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18043A11B
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18043A11B:

		    if (item == 0)
                goto INSN_18043A4E7
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18043A2DC
            endif
		    System.Object[] local31 = new System.Object[4]

		    if (local31 == 0)
                goto INSN_18043A18C
            endif

		    if (local31 == 0)
                goto INSN_18043A7DB
            endif

		    INSN_18043A18C:
		    local31[0] = local31
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18043A1DB
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18043A7FB
            endif

		    INSN_18043A1DB:
		    local31[1] = castleAreaConnection_ChunkId2
		    ulong local34 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18043A22B
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18043A81B
            endif

		    INSN_18043A22B:
		    local31[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18043A27C
            endif

		    if (40 == 0)
                goto INSN_18043A83B
            endif

		    INSN_18043A27C:
		    local31[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local31) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18043A2DC:
		    ulong local39 = 0
		    ulong local40 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local40, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18043A4B1
            endif
		    System.Object[] local42 = new System.Object[4]

		    if (local42 == 0)
                goto INSN_18043A364
            endif

		    if (local42 == 0)
                goto INSN_18043A85B
            endif

		    INSN_18043A364:
		    local42[0] = local42
		      = this.

		    if (local42 == 0)
                goto INSN_18043A3B3
            endif

		    if (local42 == 0)
                goto INSN_18043A87B
            endif

		    INSN_18043A3B3:
		    local42[1] = local42

		    if (local42 == 0)
                goto INSN_18043A400
            endif

		    if (local42 == 0)
                goto INSN_18043A89B
            endif

		    INSN_18043A400:
		    local42[2] = local42

		    if (40 == 0)
                goto INSN_18043A451
            endif

		    if (40 == 0)
                goto INSN_18043A8BB
            endif

		    INSN_18043A451:
		    local42[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18043A4B1:
		    ulong local47 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local47, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18043A4E7:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18043A571
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18043A571
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_18043A571:

		if (item == 0)
            goto INSN_18043A585
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_18043A585:

		if (item == 0)
            goto INSN_18043A636
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean2 == False)
            goto INSN_18043A609
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_18043A609:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_18043A636:

		if ( == 0)
            goto INSN_18043A6A1
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18043A6A1
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_18043A6A1:

		if ( == 0)
            goto INSN_18043A713
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18043A713
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18043A713:

		if ( == 0)
            goto INSN_18043A75C
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18043A75C
        endif

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18043A75C:

		if ( == 0)
            goto INSN_18043A7B7
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18043A7B7
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_18043A7B7:
		return
		throw new System.NullReferenceException()

		INSN_18043A7DB:

		INSN_18043A7FB:

		INSN_18043A81B:

		INSN_18043A83B:

		INSN_18043A85B:

		INSN_18043A87B:

		INSN_18043A89B:

		INSN_18043A8BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kjghhffif
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 8) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_180439B78
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_180439B78:

		    if (boolean3 == False)
                goto INSN_180439BBC
            endif
		    ulong local29 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local29, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local32 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local32, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local35 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local35, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_180439BBC:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_180439C46
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_180439C46
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180439C46:

		if (local3 == 0)
            goto INSN_180439C5E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean6

		INSN_180439C5E:

		if (local3 == 0)
            goto INSN_180439D10
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean8

		if (boolean7 == False)
            goto INSN_180439CE6
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180439CE6:

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean9

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean11

		INSN_180439D10:

		if ( == 0)
            goto INSN_180439D65
        endif

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		if (boolean12 == False)
            goto INSN_180439D65
        endif

		System.Single single = netBuffer.ReadFloat()
		this.Rotation_Value = single

		System.Single single2 = netBuffer.ReadFloat()
		this. = single2

		System.Single single3 = netBuffer.ReadFloat()
		this. = single3

		System.Single single4 = netBuffer.ReadFloat()
		this. = single4

		INSN_180439D65:

		if ( == 0)
            goto INSN_180439DD5
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		if (boolean13 == False)
            goto INSN_180439DD5
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180439DD5:

		if ( == 0)
            goto INSN_180439E19
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		if (boolean14 == False)
            goto INSN_180439E19
        endif
		ulong local83 = 0

		System.Int32 int324 = netBuffer.ReadRangedInteger(local83, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int324

		INSN_180439E19:

		if ( == 0)
            goto INSN_180439E5E
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		if (boolean15 == False)
            goto INSN_180439E5E
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Translation_Value = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.Translation_Value.y = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.Translation_Value.z = single7

		INSN_180439E5E:
		return


