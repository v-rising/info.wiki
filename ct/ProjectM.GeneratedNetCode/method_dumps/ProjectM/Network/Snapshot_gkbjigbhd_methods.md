Type: Snapshot_gkbjigbhd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gkbjigbhd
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

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184EB99CD
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EB99CD:

		    if (item == 0)
                goto INSN_184EB9DAF
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184EB9B99
            endif
		    System.Object[] local39 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local39 == 0)
                goto INSN_184EB9A41
            endif

		    if (local39 == 0)
                goto INSN_184EBACE8
            endif

		    INSN_184EB9A41:
		    local39[0] = local39
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EB9A93
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EBAD08
            endif

		    INSN_184EB9A93:
		    local39[1] = castleAreaConnection_ChunkId2
		    ulong local42 = 0

		    if (local43 == 0)
                goto INSN_184EB9AE5
            endif

		    if (local43 == 0)
                goto INSN_184EBAD28
            endif

		    INSN_184EB9AE5:
		    local39[2] = local43

		    if (local45 == 0)
                goto INSN_184EB9B38
            endif

		    if (local45 == 0)
                goto INSN_184EBAD48
            endif

		    INSN_184EB9B38:
		    local39[3] = local45

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local39) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184EB9B99:
		    ulong local50 = 0
		    ulong local51 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184EB9D79
            endif
		    System.Object[] local53 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local53 == 0)
                goto INSN_184EB9C24
            endif

		    if (local53 == 0)
                goto INSN_184EBAD68
            endif

		    INSN_184EB9C24:
		    local53[0] = local53
		      = this.

		    if (local53 == 0)
                goto INSN_184EB9C76
            endif

		    if (local53 == 0)
                goto INSN_184EBAD88
            endif

		    INSN_184EB9C76:
		    local53[1] = local53

		    if (local55 == 0)
                goto INSN_184EB9CC5
            endif

		    if (local55 == 0)
                goto INSN_184EBADA8
            endif

		    INSN_184EB9CC5:
		    local53[2] = local55

		    if (local57 == 0)
                goto INSN_184EB9D18
            endif

		    if (local57 == 0)
                goto INSN_184EBADC8
            endif

		    INSN_184EB9D18:
		    local53[3] = local57

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184EB9D79:
		    ulong local61 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local61, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184EB9DAF:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184EB9EA0
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local71 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184EB9EA0
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local71 += 1

		System.Int32 length3 = .Length

		INSN_184EB9EA0:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local83 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_184EB9F80
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local83 += 1

		System.Int32 length6 = .Length

		INSN_184EB9F80:

		if ( == 0)
            goto INSN_184EB9FF4
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184EB9FF4
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184EB9FF4:

		if ( == 0)
            goto INSN_184EBA032
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184EBA032
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_184EBA032:

		if ( == 0)
            goto INSN_184EBA049
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184EBA049:

		if ( == 0)
            goto INSN_184EBA101
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184EBA0D1
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184EBA0D1:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184EBA101:

		if ( == 0)
            goto INSN_184EBA663
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184EBA1D7
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184EBA1D7:
		ulong local129 = 0

		if (boolean5 == False)
            goto INSN_184EBA418
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local129 > health_MaxRecoveryHealth)
            goto INSN_184EBA201
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184EBA3AB
        endif

		INSN_184EBA201:
		System.Object[] local131 = new System.Object[4]

		if (local131 == 0)
            goto INSN_184EBA255
        endif

		if (local131 == 0)
            goto INSN_184EBADE8
        endif

		INSN_184EBA255:
		local131[0] = local131
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local131 == 0)
            goto INSN_184EBA2AB
        endif

		if (local131 == 0)
            goto INSN_184EBAE14
        endif

		INSN_184EBA2AB:
		local131[1] = local131

		if (local135 == 0)
            goto INSN_184EBA2FD
        endif

		if (local135 == 0)
            goto INSN_184EBAE34
        endif

		INSN_184EBA2FD:
		local131[2] = local135

		if (local135 == 0)
            goto INSN_184EBA34F
        endif

		if (local135 == 0)
            goto INSN_184EBAE54
        endif

		INSN_184EBA34F:
		local131[3] = local135

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local131) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184EBA3AB:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EBA3BE
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184EBA3C1
        endif

		INSN_184EBA3BE:

		INSN_184EBA3C1:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EBA3D5
        endif

		if (local129 <= 100000)
            goto INSN_184EBA3D8
        endif

		INSN_184EBA3D5:
		ulong local143 = 0

		INSN_184EBA3D8:
		ulong local145 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local143, local145, 100000, local146) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EBA418:

		if (boolean5 == False)
            goto INSN_184EBA42E
        endif

		netBuffer.Write(local143) //(Double source)

		INSN_184EBA42E:

		if (boolean5 == False)
            goto INSN_184EBA663
        endif
		System.Single health_Value = this.Health_Value

		if (local129 > health_Value)
            goto INSN_184EBA44C
        endif

		if (health_Value <= 100000)
            goto INSN_184EBA5F6
        endif

		INSN_184EBA44C:
		System.Object[] local149 = new System.Object[4]

		if (local149 == 0)
            goto INSN_184EBA4A0
        endif

		if (local149 == 0)
            goto INSN_184EBAE74
        endif

		INSN_184EBA4A0:
		local149[0] = local149
		System.Single health_Value2 = this.Health_Value

		if (local149 == 0)
            goto INSN_184EBA4F6
        endif

		if (local149 == 0)
            goto INSN_184EBAE9A
        endif

		INSN_184EBA4F6:
		local149[1] = local149

		if (local153 == 0)
            goto INSN_184EBA548
        endif

		if (local153 == 0)
            goto INSN_184EBAEBA
        endif

		INSN_184EBA548:
		local149[2] = local153

		if (local153 == 0)
            goto INSN_184EBA59A
        endif

		if (local153 == 0)
            goto INSN_184EBAEDA
        endif

		INSN_184EBA59A:
		local149[3] = local153

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local149) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184EBA5F6:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EBA609
        endif

		if (health_Value3 <= 100000)
            goto INSN_184EBA60C
        endif

		INSN_184EBA609:

		INSN_184EBA60C:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EBA620
        endif

		if (local129 <= 100000)
            goto INSN_184EBA623
        endif

		INSN_184EBA620:
		ulong local161 = 0

		INSN_184EBA623:
		ulong local163 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local161, local163, 100000, local164) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EBA663:

		if ( == 0)
            goto INSN_184EBA67A
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184EBA67A:

		if ( == 0)
            goto INSN_184EBAAAB
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184EBAAAB
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant347 <= 0xFFF)
            goto INSN_184EBA8D5
        endif
		System.Object[] local175 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local175[0] = local175
		local175[1] = local175
		local175[2] = local179
		local175[3] = local181

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local175) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_184EBA8D5:
		ulong local187 = 0

		System.Int32 int324 = netBuffer.WriteRangedInteger(local187, True, True) //(Int32 min, Int32 max, Int32 value)

		if (boolean5 <= True)
            goto INSN_184EBAA5D
        endif
		System.Object[] local189 = new System.Object[4]
		local189[0] = local189
		local189[1] = local189



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gkbjigbhd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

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
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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
                goto INSN_184EB8E84
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EB8E84:

		    if ( == 0)
                goto INSN_184EB8ECD
            endif
		    ulong local37 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local37, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local40 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local40, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local43 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local43, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184EB8ECD:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184EB8FCA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local52 = 0

		if (int324 <= 0)
            goto INSN_184EB8FCA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local52 += 1

		INSN_184EB8FCA:

		if ( == 0)
            goto INSN_184EB90A7
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local64 = 0

		if (int326 <= 0)
            goto INSN_184EB90A7
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local64 += 1

		INSN_184EB90A7:

		if ( == 0)
            goto INSN_184EB9115
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184EB9115
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB9115:

		if ( == 0)
            goto INSN_184EB9139
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184EB9139
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184EB9139:

		if ( == 0)
            goto INSN_184EB914D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184EB914D:

		if ( == 0)
            goto INSN_184EB91FA
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184EB91D0
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB91D0:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_184EB91FA:

		if ( == 0)
            goto INSN_184EB9321
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_184EB9275
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184EB9275:

		if (boolean14 == False)
            goto INSN_184EB92C0
        endif
		ulong local114 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local114, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184EB92C0:

		if (boolean15 == False)
            goto INSN_184EB92D5
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EB92D5:

		if ( == 0)
            goto INSN_184EB9321
        endif
		ulong local119 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local119, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184EB9321:

		if ( == 0)
            goto INSN_184EB9335
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean18

		INSN_184EB9335:

		if ( == 0)
            goto INSN_184EB9461
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local129 = 0

		if (int328 <= 0)
            goto INSN_184EB9461
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int329 = netBuffer.ReadInt32()
		ulong local138 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local138, 0xFFF) //(Int32 min, Int32 max)
		ulong local141 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local141, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int3212 = netBuffer.Add(local141) //(T elem)
		local129 += 1

		INSN_184EB9461:

		if ( == 0)
            goto INSN_184EB9542
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EB94B4
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184EB94B4:

		if (boolean20 == False)
            goto INSN_184EB94D9
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184EB94D9:

		if (boolean21 == False)
            goto INSN_184EB94F3
        endif
		ulong local159 = 0
		System.Int32 3 = 3

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local159, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3213

		INSN_184EB94F3:

		if ( == 0)
            goto INSN_184EB9534
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant132

		INSN_184EB9534:

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean23

		INSN_184EB9542:

		if ( == 0)
            goto INSN_184EB95B8
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_184EB95B8
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EB95B8:

		if ( == 0)
            goto INSN_184EB9603
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_184EB9603
        endif
		ulong local175 = 0

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local175, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3214

		INSN_184EB9603:
		return


