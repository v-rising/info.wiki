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
                goto INSN_1836F367D
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1836F367D:

		    if (item == 0)
                goto INSN_1836F3A5F
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1836F3849
            endif
		    System.Object[] local39 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local39 == 0)
                goto INSN_1836F36F1
            endif

		    if (local39 == 0)
                goto INSN_1836F4998
            endif

		    INSN_1836F36F1:
		    local39[0] = local39
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1836F3743
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1836F49B8
            endif

		    INSN_1836F3743:
		    local39[1] = castleAreaConnection_ChunkId2
		    ulong local42 = 0

		    if (local43 == 0)
                goto INSN_1836F3795
            endif

		    if (local43 == 0)
                goto INSN_1836F49D8
            endif

		    INSN_1836F3795:
		    local39[2] = local43

		    if (local45 == 0)
                goto INSN_1836F37E8
            endif

		    if (local45 == 0)
                goto INSN_1836F49F8
            endif

		    INSN_1836F37E8:
		    local39[3] = local45

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local39) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1836F3849:
		    ulong local50 = 0
		    ulong local51 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1836F3A29
            endif
		    System.Object[] local53 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local53 == 0)
                goto INSN_1836F38D4
            endif

		    if (local53 == 0)
                goto INSN_1836F4A18
            endif

		    INSN_1836F38D4:
		    local53[0] = local53
		      = this.

		    if (local53 == 0)
                goto INSN_1836F3926
            endif

		    if (local53 == 0)
                goto INSN_1836F4A38
            endif

		    INSN_1836F3926:
		    local53[1] = local53

		    if (local55 == 0)
                goto INSN_1836F3975
            endif

		    if (local55 == 0)
                goto INSN_1836F4A58
            endif

		    INSN_1836F3975:
		    local53[2] = local55

		    if (local57 == 0)
                goto INSN_1836F39C8
            endif

		    if (local57 == 0)
                goto INSN_1836F4A78
            endif

		    INSN_1836F39C8:
		    local53[3] = local57

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1836F3A29:
		    ulong local61 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local61, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1836F3A5F:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1836F3B50
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local71 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1836F3B50
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local71 += 1

		System.Int32 length3 = .Length

		INSN_1836F3B50:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local83 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1836F3C30
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local83 += 1

		System.Int32 length6 = .Length

		INSN_1836F3C30:

		if ( == 0)
            goto INSN_1836F3CA4
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1836F3CA4
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1836F3CA4:

		if ( == 0)
            goto INSN_1836F3CE2
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1836F3CE2
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_1836F3CE2:

		if ( == 0)
            goto INSN_1836F3CF9
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_1836F3CF9:

		if ( == 0)
            goto INSN_1836F3DB1
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1836F3D81
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1836F3D81:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_1836F3DB1:

		if ( == 0)
            goto INSN_1836F4313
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
            goto INSN_1836F3E87
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1836F3E87:
		ulong local129 = 0

		if (boolean5 == False)
            goto INSN_1836F40C8
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local129 > health_MaxRecoveryHealth)
            goto INSN_1836F3EB1
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1836F405B
        endif

		INSN_1836F3EB1:
		System.Object[] local131 = new System.Object[4]

		if (local131 == 0)
            goto INSN_1836F3F05
        endif

		if (local131 == 0)
            goto INSN_1836F4A98
        endif

		INSN_1836F3F05:
		local131[0] = local131
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local131 == 0)
            goto INSN_1836F3F5B
        endif

		if (local131 == 0)
            goto INSN_1836F4AC4
        endif

		INSN_1836F3F5B:
		local131[1] = local131

		if (local135 == 0)
            goto INSN_1836F3FAD
        endif

		if (local135 == 0)
            goto INSN_1836F4AE4
        endif

		INSN_1836F3FAD:
		local131[2] = local135

		if (local135 == 0)
            goto INSN_1836F3FFF
        endif

		if (local135 == 0)
            goto INSN_1836F4B04
        endif

		INSN_1836F3FFF:
		local131[3] = local135

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local131) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1836F405B:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1836F406E
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_1836F4071
        endif

		INSN_1836F406E:

		INSN_1836F4071:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1836F4085
        endif

		if (local129 <= 100000)
            goto INSN_1836F4088
        endif

		INSN_1836F4085:
		ulong local143 = 0

		INSN_1836F4088:
		ulong local145 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local143, local145, 100000, local146) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1836F40C8:

		if (boolean5 == False)
            goto INSN_1836F40DE
        endif

		netBuffer.Write(local143) //(Double source)

		INSN_1836F40DE:

		if (boolean5 == False)
            goto INSN_1836F4313
        endif
		System.Single health_Value = this.Health_Value

		if (local129 > health_Value)
            goto INSN_1836F40FC
        endif

		if (health_Value <= 100000)
            goto INSN_1836F42A6
        endif

		INSN_1836F40FC:
		System.Object[] local149 = new System.Object[4]

		if (local149 == 0)
            goto INSN_1836F4150
        endif

		if (local149 == 0)
            goto INSN_1836F4B24
        endif

		INSN_1836F4150:
		local149[0] = local149
		System.Single health_Value2 = this.Health_Value

		if (local149 == 0)
            goto INSN_1836F41A6
        endif

		if (local149 == 0)
            goto INSN_1836F4B4A
        endif

		INSN_1836F41A6:
		local149[1] = local149

		if (local153 == 0)
            goto INSN_1836F41F8
        endif

		if (local153 == 0)
            goto INSN_1836F4B6A
        endif

		INSN_1836F41F8:
		local149[2] = local153

		if (local153 == 0)
            goto INSN_1836F424A
        endif

		if (local153 == 0)
            goto INSN_1836F4B8A
        endif

		INSN_1836F424A:
		local149[3] = local153

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local149) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1836F42A6:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1836F42B9
        endif

		if (health_Value3 <= 100000)
            goto INSN_1836F42BC
        endif

		INSN_1836F42B9:

		INSN_1836F42BC:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1836F42D0
        endif

		if (local129 <= 100000)
            goto INSN_1836F42D3
        endif

		INSN_1836F42D0:
		ulong local161 = 0

		INSN_1836F42D3:
		ulong local163 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local161, local163, 100000, local164) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1836F4313:

		if ( == 0)
            goto INSN_1836F432A
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_1836F432A:

		if ( == 0)
            goto INSN_1836F475B
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_1836F475B
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant347 <= 0xFFF)
            goto INSN_1836F4585
        endif
		System.Object[] local175 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local175[0] = local175
		local175[1] = local175
		local175[2] = local179
		local175[3] = local181

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local175) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_1836F4585:
		ulong local187 = 0

		System.Int32 int324 = netBuffer.WriteRangedInteger(local187, True, True) //(Int32 min, Int32 max, Int32 value)

		if (boolean5 <= True)
            goto INSN_1836F470D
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
                goto INSN_1836F2B34
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836F2B34:

		    if ( == 0)
                goto INSN_1836F2B7D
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

		    INSN_1836F2B7D:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1836F2C7A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local52 = 0

		if (int324 <= 0)
            goto INSN_1836F2C7A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local52 += 1

		INSN_1836F2C7A:

		if ( == 0)
            goto INSN_1836F2D57
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local64 = 0

		if (int326 <= 0)
            goto INSN_1836F2D57
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local64 += 1

		INSN_1836F2D57:

		if ( == 0)
            goto INSN_1836F2DC5
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1836F2DC5
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836F2DC5:

		if ( == 0)
            goto INSN_1836F2DE9
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1836F2DE9
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1836F2DE9:

		if ( == 0)
            goto INSN_1836F2DFD
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1836F2DFD:

		if ( == 0)
            goto INSN_1836F2EAA
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_1836F2E80
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836F2E80:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1836F2EAA:

		if ( == 0)
            goto INSN_1836F2FD1
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_1836F2F25
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1836F2F25:

		if (boolean14 == False)
            goto INSN_1836F2F70
        endif
		ulong local114 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local114, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1836F2F70:

		if (boolean15 == False)
            goto INSN_1836F2F85
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1836F2F85:

		if ( == 0)
            goto INSN_1836F2FD1
        endif
		ulong local119 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local119, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1836F2FD1:

		if ( == 0)
            goto INSN_1836F2FE5
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean18

		INSN_1836F2FE5:

		if ( == 0)
            goto INSN_1836F3111
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local129 = 0

		if (int328 <= 0)
            goto INSN_1836F3111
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

		INSN_1836F3111:

		if ( == 0)
            goto INSN_1836F31F2
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1836F3164
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1836F3164:

		if (boolean20 == False)
            goto INSN_1836F3189
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1836F3189:

		if (boolean21 == False)
            goto INSN_1836F31A3
        endif
		ulong local159 = 0
		System.Int32 3 = 3

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local159, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3213

		INSN_1836F31A3:

		if ( == 0)
            goto INSN_1836F31E4
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant132

		INSN_1836F31E4:

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean23

		INSN_1836F31F2:

		if ( == 0)
            goto INSN_1836F3268
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_1836F3268
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1836F3268:

		if ( == 0)
            goto INSN_1836F32B3
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_1836F32B3
        endif
		ulong local175 = 0

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local175, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3214

		INSN_1836F32B3:
		return


