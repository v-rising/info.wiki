Type: Snapshot_ajkjfhhcgb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajkjfhhcgb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 21 = 21
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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

		if (item != 0)
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18321C5D8
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18321C5D8:

		    if (item == 0)
                goto INSN_18321C9A4
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18321C799
            endif
		    System.Object[] local30 = new System.Object[4]

		    if (local30 == 0)
                goto INSN_18321C649
            endif

		    if (local30 == 0)
                goto INSN_18321CC90
            endif

		    INSN_18321C649:
		    local30[0] = local30
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18321C698
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18321CCB0
            endif

		    INSN_18321C698:
		    local30[1] = castleAreaConnection_ChunkId2
		    ulong local33 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18321C6E8
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18321CCD0
            endif

		    INSN_18321C6E8:
		    local30[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18321C739
            endif

		    if (40 == 0)
                goto INSN_18321CCF0
            endif

		    INSN_18321C739:
		    local30[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local30) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18321C799:
		    ulong local38 = 0
		    ulong local39 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local39, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18321C96E
            endif
		    System.Object[] local41 = new System.Object[4]

		    if (local41 == 0)
                goto INSN_18321C821
            endif

		    if (local41 == 0)
                goto INSN_18321CD10
            endif

		    INSN_18321C821:
		    local41[0] = local41
		      = this.

		    if (local41 == 0)
                goto INSN_18321C870
            endif

		    if (local41 == 0)
                goto INSN_18321CD30
            endif

		    INSN_18321C870:
		    local41[1] = local41

		    if (local41 == 0)
                goto INSN_18321C8BD
            endif

		    if (local41 == 0)
                goto INSN_18321CD50
            endif

		    INSN_18321C8BD:
		    local41[2] = local41

		    if (40 == 0)
                goto INSN_18321C90E
            endif

		    if (40 == 0)
                goto INSN_18321CD70
            endif

		    INSN_18321C90E:
		    local41[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18321C96E:
		    ulong local46 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18321C9A4:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18321C9F7
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18321C9F7
        endif

		netBuffer.Write()

		INSN_18321C9F7:

		if (item == 0)
            goto INSN_18321CA0B
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_18321CA0B:

		if (item == 0)
            goto INSN_18321CA7C
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18321CA7C
        endif
		ProjectM.Network.NetworkId respawnPoint_RespawnPointOwner = this.RespawnPoint_RespawnPointOwner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, respawnPoint_RespawnPointOwner) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_18321CA7C:

		if ( == 0)
            goto INSN_18321CBB1
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_18321CB24
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18321CB24:

		if (boolean2 == False)
            goto INSN_18321CB49
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18321CB49:

		if (boolean2 == False)
            goto INSN_18321CB6A
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18321CB6A:

		if (boolean2 == False)
            goto INSN_18321CBA2
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18321CBA2:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_18321CBB1:

		if ( == 0)
            goto INSN_18321CC23
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18321CC23
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_18321CC23:

		if ( == 0)
            goto INSN_18321CC6C
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18321CC6C
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18321CC6C:
		return
		throw new System.NullReferenceException()

		INSN_18321CC90:

		INSN_18321CCB0:

		INSN_18321CCD0:

		INSN_18321CCF0:

		INSN_18321CD10:

		INSN_18321CD30:

		INSN_18321CD50:

		INSN_18321CD70:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajkjfhhcgb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18321C09A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18321C09A:

		    if (boolean3 == False)
                goto INSN_18321C0DE
            endif
		    ulong local28 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local28, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local31 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local31, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local34 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local34, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_18321C0DE:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_18321C11C
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18321C11C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18321C11C:

		if (local3 == 0)
            goto INSN_18321C12F
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean6

		INSN_18321C12F:

		if (local3 == 0)
            goto INSN_18321C19D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18321C19D
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.RespawnPoint_RespawnPointOwner = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18321C19D:

		if (local3 == 0)
            goto INSN_18321C27D
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_18321C1EF
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_18321C1EF:

		if (boolean9 == False)
            goto INSN_18321C214
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_18321C214:

		if (boolean10 == False)
            goto INSN_18321C22E
        endif
		ulong local66 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local66, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_18321C22E:

		if (boolean11 == False)
            goto INSN_18321C26F
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant66

		INSN_18321C26F:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean12

		INSN_18321C27D:

		if ( == 0)
            goto INSN_18321C2ED
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		if (boolean13 == False)
            goto INSN_18321C2ED
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18321C2ED:

		if ( == 0)
            goto INSN_18321C319
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		if (boolean14 == False)
            goto INSN_18321C319
        endif
		ulong local82 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local82, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_18321C319:
		return


