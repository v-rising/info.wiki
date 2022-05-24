Type: Snapshot_gfkeekbkb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gfkeekbkb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies>& buffer_TeamAllies)
		ulong local6 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184EB0E96
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EB0E96:

		    if (item == 0)
                goto INSN_184EB1247
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184EB104B
            endif
		    System.Object[] local26 = new System.Object[4]

		    if (local26 == 0)
                goto INSN_184EB0F09
            endif

		    if (local26 == 0)
                goto INSN_184EB1352
            endif

		    INSN_184EB0F09:
		    local26[0] = local26
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB0F57
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB1372
            endif

		    INSN_184EB0F57:
		    local26[1] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB0FA3
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB1392
            endif

		    INSN_184EB0FA3:
		    local26[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB0FF0
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB13B2
            endif

		    INSN_184EB0FF0:
		    local26[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local26) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184EB104B:
		    ulong local33 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local33, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184EB1210
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_184EB10CE
            endif

		    if (local35 == 0)
                goto INSN_184EB13D2
            endif

		    INSN_184EB10CE:
		    local35[0] = local35
		      = this.

		    if (local35 == 0)
                goto INSN_184EB111C
            endif

		    if (local35 == 0)
                goto INSN_184EB13F2
            endif

		    INSN_184EB111C:
		    local35[1] = local35

		    if (local35 == 0)
                goto INSN_184EB1168
            endif

		    if (local35 == 0)
                goto INSN_184EB1412
            endif

		    INSN_184EB1168:
		    local35[2] = local35

		    if (local35 == 0)
                goto INSN_184EB11B5
            endif

		    if (local35 == 0)
                goto INSN_184EB1432
            endif

		    INSN_184EB11B5:
		    local35[3] = local35

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184EB1210:
		    ulong local40 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local40, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184EB1247:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184EB132B
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184EB132B
        endif

		ProjectM.Network.Snapshot_TeamAllies item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local6 += 1

		System.Int32 length3 = .Length

		INSN_184EB132B:
		return
		throw new System.NullReferenceException()

		INSN_184EB1352:

		INSN_184EB1372:

		INSN_184EB1392:

		INSN_184EB13B2:

		INSN_184EB13D2:

		INSN_184EB13F2:

		INSN_184EB1412:

		INSN_184EB1432:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gfkeekbkb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies> buffer_TeamAllies)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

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
                goto INSN_184EB0B04
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EB0B04:

		    if (boolean3 == False)
                goto INSN_184EB0B48
            endif
		    ulong local24 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local24, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local27 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local27, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local30 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local30, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184EB0B48:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_184EB0C24
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_TeamAllies.Clear()

		if (int324 <= 0)
            goto INSN_184EB0C24
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = buffer_TeamAllies.Add()
		local5 += 1

		INSN_184EB0C24:
		return


