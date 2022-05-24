Type: Snapshot_aibekkdcci


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aibekkdcci
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)

		if (constant1 == 0)
		endif
        
		ulong local5 = 0
		System.Int32 27 = 27
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = this.Item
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

		if (item == 0)
            goto INSN_1835D7960
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_1835D752F
        endif

		netBuffer.Write()

		INSN_1835D752F:

		if (item == 0)
            goto INSN_1835D757B
        endif
		ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1835D757B:

		if (item == 0)
            goto INSN_1835D7947
        endif
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		if (castleAreaConnection_ChunkId <= 40)
            goto INSN_1835D773C
        endif
		System.Object[] local31 = new System.Object[4]

		if (local31 == 0)
            goto INSN_1835D75EC
        endif

		if (local31 == 0)
            goto INSN_1835D7CE5
        endif

		INSN_1835D75EC:
		local31[0] = local31
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_1835D763B
        endif

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_1835D7D05
        endif

		INSN_1835D763B:
		local31[1] = castleAreaConnection_ChunkId2
		ulong local34 = 0

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_1835D768B
        endif

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_1835D7D25
        endif

		INSN_1835D768B:
		local31[2] = castleAreaConnection_ChunkId2

		if (40 == 0)
            goto INSN_1835D76DC
        endif

		if (40 == 0)
            goto INSN_1835D7D45
        endif

		INSN_1835D76DC:
		local31[3] = 40

		System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local31) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		INSN_1835D773C:
		ulong local39 = 0
		ulong local40 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local40, 40, 40) //(Int32 min, Int32 max, Int32 value)
		  = this.

		if (int32 <= 40)
            goto INSN_1835D7911
        endif
		System.Object[] local42 = new System.Object[4]

		if (local42 == 0)
            goto INSN_1835D77C4
        endif

		if (local42 == 0)
            goto INSN_1835D7D65
        endif

		INSN_1835D77C4:
		local42[0] = local42
		  = this.

		if (local42 == 0)
            goto INSN_1835D7813
        endif

		if (local42 == 0)
            goto INSN_1835D7D85
        endif

		INSN_1835D7813:
		local42[1] = local42

		if (local42 == 0)
            goto INSN_1835D7860
        endif

		if (local42 == 0)
            goto INSN_1835D7DA5
        endif

		INSN_1835D7860:
		local42[2] = local42

		if (40 == 0)
            goto INSN_1835D78B1
        endif

		if (40 == 0)
            goto INSN_1835D7DC5
        endif

		INSN_1835D78B1:
		local42[3] = 40

		System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		  = this.

		INSN_1835D7911:
		ulong local47 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local47, 40, 40) //(Int32 min, Int32 max, Int32 value)
		System.Int32 2 = 2

		System.Int32 int323 = netBuffer.WriteRangedInteger()

		INSN_1835D7947:
		System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)

		INSN_1835D7960:

		if (item == 0)
            goto INSN_1835D79D1
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int323) //(Boolean value)

		if (int323 == 0)
            goto INSN_1835D79D1
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1835D79D1:

		if (40 == 0)
            goto INSN_1835D7A0B
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1835D7A0B
        endif

		netBuffer.Write(boolean2) //(Double source)

		INSN_1835D7A0B:

		if (local39 == 0)
            goto INSN_1835D7A1F
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_1835D7A1F:

		if ( == 0)
            goto INSN_1835D7AD1
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1835D7AA4
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1835D7AA4:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_1835D7AD1:

		if ( == 0)
            goto INSN_1835D7C06
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1835D7B79
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1835D7B79:

		if (boolean3 == False)
            goto INSN_1835D7B9E
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1835D7B9E:

		if (boolean3 == False)
            goto INSN_1835D7BBF
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1835D7BBF:

		if (boolean3 == False)
            goto INSN_1835D7BF7
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1835D7BF7:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_1835D7C06:

		if ( == 0)
            goto INSN_1835D7C78
        endif
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1835D7C78
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1835D7C78:

		if ( == 0)
            goto INSN_1835D7CC1
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1835D7CC1
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1835D7CC1:
		return
		throw new System.NullReferenceException()

		INSN_1835D7CE5:

		INSN_1835D7D05:

		INSN_1835D7D25:

		INSN_1835D7D45:

		INSN_1835D7D65:

		INSN_1835D7D85:

		INSN_1835D7DA5:

		INSN_1835D7DC5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aibekkdcci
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
                goto INSN_1835D6F76
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835D6F76:

		    if (boolean3 == False)
                goto INSN_1835D6FBA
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

		    INSN_1835D6FBA:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_1835D703E
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1835D703E
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835D703E:

		if (local3 == 0)
            goto INSN_1835D7066
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1835D7066
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1835D7066:

		if (local3 == 0)
            goto INSN_1835D7079
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1835D7079:

		if ( == 0)
            goto INSN_1835D7128
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_1835D70FE
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835D70FE:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1835D7128:

		if ( == 0)
            goto INSN_1835D720A
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		if (boolean13 == False)
            goto INSN_1835D717C
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_1835D717C:

		if (boolean14 == False)
            goto INSN_1835D71A1
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_1835D71A1:

		if (boolean15 == False)
            goto INSN_1835D71BB
        endif
		ulong local82 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local82, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_1835D71BB:

		if (boolean16 == False)
            goto INSN_1835D71FC
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant78

		INSN_1835D71FC:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_1835D720A:

		if ( == 0)
            goto INSN_1835D7287
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_1835D7287
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835D7287:

		if ( == 0)
            goto INSN_1835D72C8
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835D72C8
        endif
		ulong local98 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local98, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_1835D72C8:
		return


