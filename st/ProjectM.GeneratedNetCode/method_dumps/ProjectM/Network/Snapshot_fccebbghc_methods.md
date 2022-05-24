Type: Snapshot_fccebbghc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fccebbghc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 38 = 38
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 15) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18380B887
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18380B887:

		    if (item == 0)
                goto INSN_18380BC69
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18380BA53
            endif
		    System.Object[] local41 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local41 == 0)
                goto INSN_18380B8FB
            endif

		    if (local41 == 0)
                goto INSN_18380CA52
            endif

		    INSN_18380B8FB:
		    local41[0] = local41
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18380B94D
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18380CA72
            endif

		    INSN_18380B94D:
		    local41[1] = castleAreaConnection_ChunkId2
		    ulong local44 = 0

		    if (local45 == 0)
                goto INSN_18380B99F
            endif

		    if (local45 == 0)
                goto INSN_18380CA92
            endif

		    INSN_18380B99F:
		    local41[2] = local45

		    if (local47 == 0)
                goto INSN_18380B9F2
            endif

		    if (local47 == 0)
                goto INSN_18380CAB2
            endif

		    INSN_18380B9F2:
		    local41[3] = local47

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18380BA53:
		    ulong local52 = 0
		    ulong local53 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18380BC33
            endif
		    System.Object[] local55 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local55 == 0)
                goto INSN_18380BADE
            endif

		    if (local55 == 0)
                goto INSN_18380CAD2
            endif

		    INSN_18380BADE:
		    local55[0] = local55
		      = this.

		    if (local55 == 0)
                goto INSN_18380BB30
            endif

		    if (local55 == 0)
                goto INSN_18380CAF2
            endif

		    INSN_18380BB30:
		    local55[1] = local55

		    if (local57 == 0)
                goto INSN_18380BB7F
            endif

		    if (local57 == 0)
                goto INSN_18380CB12
            endif

		    INSN_18380BB7F:
		    local55[2] = local57

		    if (local59 == 0)
                goto INSN_18380BBD2
            endif

		    if (local59 == 0)
                goto INSN_18380CB32
            endif

		    INSN_18380BBD2:
		    local55[3] = local59

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local55) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18380BC33:
		    ulong local63 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local63, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18380BC69:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18380BD60
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local73 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_18380BD60
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local73 += 1

		System.Int32 length3 = .Length

		INSN_18380BD60:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local84 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18380BE3C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local84 += 1

		System.Int32 length6 = .Length

		INSN_18380BE3C:

		if ( == 0)
            goto INSN_18380BEB0
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18380BEB0
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18380BEB0:

		if ( == 0)
            goto INSN_18380BEF9
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18380BEF9
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18380BEF9:

		if ( == 0)
            goto INSN_18380BF37
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18380BF37
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_18380BF37:

		if ( == 0)
            goto INSN_18380BF4E
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_18380BF4E:

		if ( == 0)
            goto INSN_18380BF65
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_18380BF65:

		if ( == 0)
            goto INSN_18380C3A3
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_18380C3A3
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean5 = .TryAdd()

		netBuffer.Write()

		if (constant239 <= 0xFFF)
            goto INSN_18380C1C5
        endif
		System.Object[] local117 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local117[0] = local117
		local117[1] = local117
		local117[2] = local121
		local117[3] = local123

		System.String string3 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local117) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_18380C1C5:
		ulong local129 = 0

		System.Int32 int325 = netBuffer.WriteRangedInteger(local129, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		if (local8 <= 0xFFF)
            goto INSN_18380C355
        endif
		System.Object[] local131 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID4 = data.PrefabGUID
		local131[0] = local131
		local131[1] = local133
		local131[2] = local135
		local131[3] = local137

		System.String string4 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local131) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)

		if (local8 <= 0xFFF)
            goto INSN_18380C355
        endif

		INSN_18380C355:
		ulong local143 = 0

		System.Int32 int326 = netBuffer.WriteRangedInteger(local143, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		local123 += 1

		System.Int32 length9 = netBuffer.Length

		INSN_18380C3A3:

		if ( == 0)
            goto INSN_18380C417
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(length9) //(Boolean value)

		if (length9 == 0)
            goto INSN_18380C417
        endif
		ProjectM.Network.NetworkId respawnPoint_RespawnPointOwner = this.RespawnPoint_RespawnPointOwner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, respawnPoint_RespawnPointOwner) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18380C417:

		if ( == 0)
            goto INSN_18380C7CD
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		netBuffer.Write(boolean6) //(Boolean value)

		netBuffer.Write(boolean6) //(Boolean value)

		netBuffer.Write(boolean6) //(Boolean value)
		System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		if (boolean6 == False)
            goto INSN_18380C721
        endif
		System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale
		ulong local163 = 0

		if (local163 > spawnSequenceForEntity_Scale)
            goto INSN_18380C504
        endif

		if (spawnSequenceForEntity_Scale <= 100)
            goto INSN_18380C6B4
        endif

		INSN_18380C504:
		System.Object[] local164 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID5 = data.PrefabGUID

		if (local164 == 0)
            goto INSN_18380C55A
        endif

		if (local164 == 0)
            goto INSN_18380CB52
        endif

		INSN_18380C55A:
		local164[0] = local164
		System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		if (local164 == 0)
            goto INSN_18380C5B0
        endif

		if (local164 == 0)
            goto INSN_18380CC0A
        endif

		INSN_18380C5B0:
		local164[1] = local164

		if (local168 == 0)
            goto INSN_18380C602
        endif

		if (local168 == 0)
            goto INSN_18380CC2A
        endif

		INSN_18380C602:
		local164[2] = local168

		if (local168 == 0)
            goto INSN_18380C654
        endif

		if (local168 == 0)
            goto INSN_18380CC4A
        endif

		INSN_18380C654:
		local164[3] = local168

		System.String string5 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local164) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single spawnSequenceForEntity_Scale3 = this.SpawnSequenceForEntity_Scale

		INSN_18380C6B4:
		spawnSequenceForEntity_Scale2 = spawnSequenceForEntity_Scale3

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_18380C6C7
        endif

		if (spawnSequenceForEntity_Scale3 <= 100)
            goto INSN_18380C6CA
        endif

		INSN_18380C6C7:

		INSN_18380C6CA:

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_18380C6DE
        endif

		if (local163 <= 100)
            goto INSN_18380C6E1
        endif

		INSN_18380C6DE:
		ulong local176 = 0

		INSN_18380C6E1:
		ulong local178 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local176, local178, 100, local179) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18380C721:

		if (boolean6 == False)
            goto INSN_18380C76D
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_18380C76D:

		if (boolean6 == False)
            goto INSN_18380C781
        endif

		netBuffer.Write()

		INSN_18380C781:

		if (local168 == 0)
            goto INSN_18380C7CD
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_18380C7CD:

		if ( == 0)
            goto INSN_18380C90B
        endif
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		boolean6 = boolean8
		System.Int32 33 = 33

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fccebbghc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		if (local6 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18380ACCD
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18380ACCD:

		    if ( == 0)
                goto INSN_18380AD16
            endif
		    ulong local39 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local39, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local42 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local42, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local45 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local45, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_18380AD16:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18380AE0A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local54 = 0

		if (int324 <= 0)
            goto INSN_18380AE0A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local54 += 1

		INSN_18380AE0A:

		if ( == 0)
            goto INSN_18380AEE7
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local66 = 0

		if (int326 <= 0)
            goto INSN_18380AEE7
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local66 += 1

		INSN_18380AEE7:

		if ( == 0)
            goto INSN_18380AF55
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18380AF55
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18380AF55:

		if ( == 0)
            goto INSN_18380AF7E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18380AF7E
        endif
		ulong local83 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local83, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_18380AF7E:

		if ( == 0)
            goto INSN_18380AFA2
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18380AFA2
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18380AFA2:

		if ( == 0)
            goto INSN_18380AFB6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_18380AFB6:

		if ( == 0)
            goto INSN_18380AFCA
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean9

		INSN_18380AFCA:

		if ( == 0)
            goto INSN_18380B0F1
        endif

		System.Int32 int329 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local98 = 0

		if (int329 <= 0)
            goto INSN_18380B0F1
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local107 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local107, 0xFFF) //(Int32 min, Int32 max)
		ulong local110 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local110, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local110) //(T elem)
		local98 += 1

		INSN_18380B0F1:

		if ( == 0)
            goto INSN_18380B15F
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_18380B15F
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.RespawnPoint_RespawnPointOwner = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18380B15F:

		if ( == 0)
            goto INSN_18380B2C8
        endif

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()
		this.SpawnSequenceForEntity_PlayOnSelf = boolean15

		if (boolean11 == False)
            goto INSN_18380B1F6
        endif
		ulong local130 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local130, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.SpawnSequenceForEntity_Scale = single

		INSN_18380B1F6:

		if (boolean12 == False)
            goto INSN_18380B255
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnSequenceForEntity_SecondaryTarget = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18380B255:

		if (boolean13 == False)
            goto INSN_18380B268
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		this.SpawnSequenceForEntity_SequenceGuid = int3214

		INSN_18380B268:

		if ( == 0)
            goto INSN_18380B2C8
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnSequenceForEntity_Target = networkId8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18380B2C8:

		if ( == 0)
            goto INSN_18380B3A9
        endif

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		boolean13 = boolean18

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean16 == False)
            goto INSN_18380B31B
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single2

		INSN_18380B31B:

		if (boolean17 == False)
            goto INSN_18380B340
        endif

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single4

		INSN_18380B340:

		if (boolean13 == False)
            goto INSN_18380B35A
        endif
		ulong local160 = 0
		System.Int32 3 = 3

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local160, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3215

		INSN_18380B35A:

		if ( == 0)
            goto INSN_18380B39B
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant142

		INSN_18380B39B:

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean20

		INSN_18380B3A9:

		if ( == 0)
            goto INSN_18380B3DA
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_18380B3DA
        endif
		ulong local169 = 0
		System.Int32 31 = 31

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local169, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3216

		INSN_18380B3DA:

		if ( == 0)
            goto INSN_18380B448
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean22 == False)
            goto INSN_18380B448
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId9

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18380B448:

		if ( == 0)
            goto INSN_18380B493
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18380B493
        endif
		ulong local181 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local181, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3217

		INSN_18380B493:
		return


