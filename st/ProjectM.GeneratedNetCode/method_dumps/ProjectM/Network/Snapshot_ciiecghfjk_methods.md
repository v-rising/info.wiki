Type: Snapshot_ciiecghfjk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ciiecghfjk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 42 = 42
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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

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
                goto INSN_182A2E92A
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182A2E92A:

		    if (item == 0)
                goto INSN_182A2ED08
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_182A2EAED
            endif
		    System.Object[] local41 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local41 == 0)
                goto INSN_182A2E99A
            endif

		    if (local41 == 0)
                goto INSN_182A2FD2C
            endif

		    INSN_182A2E99A:
		    local41[0] = local41
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182A2E9EC
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182A2FD4C
            endif

		    INSN_182A2E9EC:
		    local41[1] = castleAreaConnection_ChunkId2
		    ulong local44 = 0

		    if (local45 == 0)
                goto INSN_182A2EA3E
            endif

		    if (local45 == 0)
                goto INSN_182A2FD6C
            endif

		    INSN_182A2EA3E:
		    local41[2] = local45

		    if (local47 == 0)
                goto INSN_182A2EA91
            endif

		    if (local47 == 0)
                goto INSN_182A2FD8C
            endif

		    INSN_182A2EA91:
		    local41[3] = local47

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_182A2EAED:
		    ulong local52 = 0
		    ulong local53 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_182A2ECCF
            endif
		    System.Object[] local55 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local55 == 0)
                goto INSN_182A2EB7C
            endif

		    if (local55 == 0)
                goto INSN_182A2FDAC
            endif

		    INSN_182A2EB7C:
		    local55[0] = local55
		      = this.

		    if (local55 == 0)
                goto INSN_182A2EBCE
            endif

		    if (local55 == 0)
                goto INSN_182A2FDCC
            endif

		    INSN_182A2EBCE:
		    local55[1] = local55

		    if (local57 == 0)
                goto INSN_182A2EC1D
            endif

		    if (local57 == 0)
                goto INSN_182A2FDEC
            endif

		    INSN_182A2EC1D:
		    local55[2] = local57

		    if (local59 == 0)
                goto INSN_182A2EC70
            endif

		    if (local59 == 0)
                goto INSN_182A2FE0C
            endif

		    INSN_182A2EC70:
		    local55[3] = local59

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local55) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_182A2ECCF:
		    ulong local63 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local63, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_182A2ED08:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_182A2EE00
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local73 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_182A2EE00
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local73 += 1

		System.Int32 length3 = .Length

		INSN_182A2EE00:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local85 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_182A2EEF0
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local85 += 1

		System.Int32 length6 = .Length

		INSN_182A2EEF0:

		if ( == 0)
            goto INSN_182A2EF64
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_182A2EF64
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_182A2EF64:

		if ( == 0)
            goto INSN_182A2EFA2
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_182A2EFA2
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_182A2EFA2:

		if ( == 0)
            goto INSN_182A2EFB9
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_182A2EFB9:

		if ( == 0)
            goto INSN_182A2F071
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_182A2F041
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_182A2F041:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_182A2F071:

		if ( == 0)
            goto INSN_182A2F5DF
        endif
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_182A2F147
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_182A2F147:
		ulong local131 = 0

		if (boolean5 == False)
            goto INSN_182A2F38E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local131 > health_MaxRecoveryHealth)
            goto INSN_182A2F171
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_182A2F321
        endif

		INSN_182A2F171:
		System.Object[] local133 = new System.Object[4]

		if (local133 == 0)
            goto INSN_182A2F1CB
        endif

		if (local133 == 0)
            goto INSN_182A2FE2C
        endif

		INSN_182A2F1CB:
		local133[0] = local133
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local133 == 0)
            goto INSN_182A2F221
        endif

		if (local133 == 0)
            goto INSN_182A2FE58
        endif

		INSN_182A2F221:
		local133[1] = local133

		if (local137 == 0)
            goto INSN_182A2F273
        endif

		if (local137 == 0)
            goto INSN_182A2FE78
        endif

		INSN_182A2F273:
		local133[2] = local137

		if (local137 == 0)
            goto INSN_182A2F2C5
        endif

		if (local137 == 0)
            goto INSN_182A2FE98
        endif

		INSN_182A2F2C5:
		local133[3] = local137

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local133) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_182A2F321:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182A2F334
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_182A2F337
        endif

		INSN_182A2F334:

		INSN_182A2F337:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182A2F34B
        endif

		if (local131 <= 100000)
            goto INSN_182A2F34E
        endif

		INSN_182A2F34B:
		ulong local145 = 0

		INSN_182A2F34E:
		ulong local147 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local145, local147, 100000, local148) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182A2F38E:

		if (boolean5 == False)
            goto INSN_182A2F3A4
        endif

		netBuffer.Write(local145) //(Double source)

		INSN_182A2F3A4:

		if (boolean5 == False)
            goto INSN_182A2F5DF
        endif
		System.Single health_Value = this.Health_Value

		if (local131 > health_Value)
            goto INSN_182A2F3C2
        endif

		if (health_Value <= 100000)
            goto INSN_182A2F572
        endif

		INSN_182A2F3C2:
		System.Object[] local151 = new System.Object[4]

		if (local151 == 0)
            goto INSN_182A2F41C
        endif

		if (local151 == 0)
            goto INSN_182A2FEB8
        endif

		INSN_182A2F41C:
		local151[0] = local151
		System.Single health_Value2 = this.Health_Value

		if (local151 == 0)
            goto INSN_182A2F472
        endif

		if (local151 == 0)
            goto INSN_182A2FEDE
        endif

		INSN_182A2F472:
		local151[1] = local151

		if (local155 == 0)
            goto INSN_182A2F4C4
        endif

		if (local155 == 0)
            goto INSN_182A2FEFE
        endif

		INSN_182A2F4C4:
		local151[2] = local155

		if (local155 == 0)
            goto INSN_182A2F516
        endif

		if (local155 == 0)
            goto INSN_182A2FF1E
        endif

		INSN_182A2F516:
		local151[3] = local155

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local151) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_182A2F572:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182A2F585
        endif

		if (health_Value3 <= 100000)
            goto INSN_182A2F588
        endif

		INSN_182A2F585:

		INSN_182A2F588:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182A2F59C
        endif

		if (local131 <= 100000)
            goto INSN_182A2F59F
        endif

		INSN_182A2F59C:
		ulong local163 = 0

		INSN_182A2F59F:
		ulong local165 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local163, local165, 100000, local166) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182A2F5DF:

		if ( == 0)
            goto INSN_182A2F61C
        endif
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_182A2F61C
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_182A2F61C:

		if ( == 0)
            goto INSN_182A2F633
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_182A2F633:

		if ( == 0)
            goto INSN_182A2FA71
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_182A2FA71
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant355 <= 0xFFF)
            goto INSN_182A2F898
        endif
		System.Object[] local181 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local181[0] = local181
		local181[1] = local181
		local181[2] = local185
		local181[3] = local187

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local181) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_182A2F898:
		ulong local193 = 0

		System.Int32 int324 = netBuffer.WriteRangedInteger(local193, True, True) //(Int32 min, Int32 max, Int32 value)

		if (boolean5 <= True)
            goto INSN_182A2FA20
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ciiecghfjk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local6, local8, 15) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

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
                goto INSN_182A2DD2A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182A2DD2A:

		    if ( == 0)
                goto INSN_182A2DD73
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

		    INSN_182A2DD73:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_182A2DE6A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local54 = 0

		if (int324 <= 0)
            goto INSN_182A2DE6A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local54 += 1

		INSN_182A2DE6A:

		if ( == 0)
            goto INSN_182A2DF47
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local66 = 0

		if (int326 <= 0)
            goto INSN_182A2DF47
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local66 += 1

		INSN_182A2DF47:

		if ( == 0)
            goto INSN_182A2DFB6
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182A2DFB6
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A2DFB6:

		if ( == 0)
            goto INSN_182A2DFDB
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182A2DFDB
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_182A2DFDB:

		if ( == 0)
            goto INSN_182A2DFF0
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_182A2DFF0:

		if ( == 0)
            goto INSN_182A2E09E
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_182A2E074
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A2E074:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_182A2E09E:

		if ( == 0)
            goto INSN_182A2E1C6
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_182A2E11A
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_182A2E11A:

		if (boolean14 == False)
            goto INSN_182A2E165
        endif
		ulong local116 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_182A2E165:

		if (boolean15 == False)
            goto INSN_182A2E17A
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182A2E17A:

		if ( == 0)
            goto INSN_182A2E1C6
        endif
		ulong local121 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local121, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_182A2E1C6:

		if ( == 0)
            goto INSN_182A2E1E9
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_182A2E1E9
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_182A2E1E9:

		if ( == 0)
            goto INSN_182A2E1FE
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_182A2E1FE:

		if ( == 0)
            goto INSN_182A2E321
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local135 = 0

		if (int328 <= 0)
            goto INSN_182A2E321
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int329 = netBuffer.ReadInt32()
		ulong local144 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local144, 0xFFF) //(Int32 min, Int32 max)
		ulong local147 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local147, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int3212 = netBuffer.Add(local147) //(T elem)
		local135 += 1

		INSN_182A2E321:

		if ( == 0)
            goto INSN_182A2E36B
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_182A2E36B
        endif

		Unity.Collections.FixedString64 fixedString64 = netBuffer.ReadFixedString64()
		this.NameableInteractable_Name = constant143
		  = fixedString64.
		this. = local121
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.NameableInteractable_Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.NameableInteractable_Name.bytes.offset0032.byte0014 = byte00142

		INSN_182A2E36B:

		if ( == 0)
            goto INSN_182A2E45F
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_182A2E3C2
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_182A2E3C2:

		if (boolean22 == False)
            goto INSN_182A2E3ED
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_182A2E3ED:

		if (boolean23 == False)
            goto INSN_182A2E40A
        endif
		ulong local171 = 0
		System.Int32 3 = 3

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local171, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3213

		INSN_182A2E40A:

		if ( == 0)
            goto INSN_182A2E44E
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant156

		INSN_182A2E44E:

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean25

		INSN_182A2E45F:

		if ( == 0)
            goto INSN_182A2E4D9
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_182A2E4D9
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A2E4D9:

		if ( == 0)
            goto INSN_182A2E528
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_182A2E528
        endif
		ulong local187 = 0

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local187, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3214

		INSN_182A2E528:
		return


