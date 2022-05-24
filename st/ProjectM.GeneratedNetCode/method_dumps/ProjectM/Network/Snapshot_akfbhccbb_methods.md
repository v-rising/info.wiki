Type: Snapshot_akfbhccbb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akfbhccbb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 39 = 39
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 10 = 10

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
                goto INSN_1832217E5
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1832217E5:

		    if (item == 0)
                goto INSN_183221BB3
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1832219A7
            endif
		    System.Object[] local38 = new System.Object[4]

		    if (local38 == 0)
                goto INSN_183221857
            endif

		    if (local38 == 0)
                goto INSN_1832226C1
            endif

		    INSN_183221857:
		    local38[0] = local38
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1832218A6
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1832226E1
            endif

		    INSN_1832218A6:
		    local38[1] = castleAreaConnection_ChunkId2
		    ulong local41 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1832218F6
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183222701
            endif

		    INSN_1832218F6:
		    local38[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_183221947
            endif

		    if (40 == 0)
                goto INSN_183222721
            endif

		    INSN_183221947:
		    local38[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1832219A7:
		    ulong local46 = 0
		    ulong local47 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local47, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_183221B7D
            endif
		    System.Object[] local49 = new System.Object[4]

		    if (local49 == 0)
                goto INSN_183221A30
            endif

		    if (local49 == 0)
                goto INSN_183222741
            endif

		    INSN_183221A30:
		    local49[0] = local49
		      = this.

		    if (local49 == 0)
                goto INSN_183221A7F
            endif

		    if (local49 == 0)
                goto INSN_183222761
            endif

		    INSN_183221A7F:
		    local49[1] = local49

		    if (local49 == 0)
                goto INSN_183221ACC
            endif

		    if (local49 == 0)
                goto INSN_183222781
            endif

		    INSN_183221ACC:
		    local49[2] = local49

		    if (40 == 0)
                goto INSN_183221B1D
            endif

		    if (40 == 0)
                goto INSN_1832227A1
            endif

		    INSN_183221B1D:
		    local49[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local49) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_183221B7D:
		    ulong local54 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local54, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_183221BB3:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_183221C9F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local63 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183221C9F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local63 += 1

		System.Int32 length3 = .Length

		INSN_183221C9F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local71 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_183221D7F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local71 += 1

		System.Int32 length6 = .Length

		INSN_183221D7F:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_183221DF2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_183221DF2:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_183221E2D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_183221E2D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_183221EC8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183221EC8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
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
            goto INSN_183221FC5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_183221FC5:
		ulong local114 = 0

		if (boolean5 == False)
            goto INSN_1832221FE
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local114 > health_MaxRecoveryHealth)
            goto INSN_183221FEE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_183222191
        endif

		INSN_183221FEE:
		System.Object[] local116 = new System.Object[4]

		if (local116 == 0)
            goto INSN_183222043
        endif

		if (local116 == 0)
            goto INSN_1832227C1
        endif

		INSN_183222043:
		local116[0] = local116

		if (local116 == 0)
            goto INSN_183222096
        endif

		if (local116 == 0)
            goto INSN_1832227ED
        endif

		INSN_183222096:
		local116[1] = local116

		if (local116 == 0)
            goto INSN_1832220E6
        endif

		if (local116 == 0)
            goto INSN_18322280D
        endif

		INSN_1832220E6:
		local116[2] = local116

		if (local116 == 0)
            goto INSN_183222136
        endif

		if (local116 == 0)
            goto INSN_18322282D
        endif

		INSN_183222136:
		local116[3] = local116

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local116) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_183222191:
		local118 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1832221A4
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1832221A7
        endif

		INSN_1832221A4:

		INSN_1832221A7:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1832221BB
        endif

		if (local114 <= 100000)
            goto INSN_1832221BE
        endif

		INSN_1832221BB:
		ulong local125 = 0

		INSN_1832221BE:
		ulong local127 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local125, local127, 100000, local128) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1832221FE:

		if (boolean5 == False)
            goto INSN_183222213
        endif

		netBuffer.Write(local125) //(Double source)

		INSN_183222213:

		if (boolean5 == False)
            goto INSN_183222440
        endif
		System.Single health_Value = this.Health_Value

		if (local114 > health_Value)
            goto INSN_183222230
        endif

		if (health_Value <= 100000)
            goto INSN_1832223D3
        endif

		INSN_183222230:
		System.Object[] local131 = new System.Object[4]

		if (local131 == 0)
            goto INSN_183222285
        endif

		if (local131 == 0)
            goto INSN_18322284D
        endif

		INSN_183222285:
		local131[0] = local131

		if (local131 == 0)
            goto INSN_1832222D8
        endif

		if (local131 == 0)
            goto INSN_183222873
        endif

		INSN_1832222D8:
		local131[1] = local131

		if (local131 == 0)
            goto INSN_183222328
        endif

		if (local131 == 0)
            goto INSN_183222893
        endif

		INSN_183222328:
		local131[2] = local131

		if (local131 == 0)
            goto INSN_183222378
        endif

		if (local131 == 0)
            goto INSN_1832228B3
        endif

		INSN_183222378:
		local131[3] = local131

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local131) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1832223D3:
		local133 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1832223E6
        endif

		if (health_Value2 <= 100000)
            goto INSN_1832223E9
        endif

		INSN_1832223E6:

		INSN_1832223E9:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1832223FD
        endif

		if (local114 <= 100000)
            goto INSN_183222400
        endif

		INSN_1832223FD:
		ulong local140 = 0

		INSN_183222400:
		ulong local142 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local140, local142, 100000, local143) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183222440:
		System.Int32 30 = 30

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18322247A
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_18322247A:
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_183222537
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_183222537:

		if (string4 == 0)
            goto INSN_18322255C
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18322255C:

		if (string4 == 0)
            goto INSN_18322257D
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18322257D:

		if (string4 == 0)
            goto INSN_1832225B6
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1832225B6:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_183222638
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_183222638:
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_183222681
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_183222681:
		return
		throw new System.NullReferenceException()

		INSN_1832226C1:

		INSN_1832226E1:

		INSN_183222701:

		INSN_183222721:

		INSN_183222741:

		INSN_183222761:

		INSN_183222781:

		INSN_1832227A1:

		INSN_1832227C1:

		INSN_1832227ED:

		INSN_18322280D:

		INSN_18322282D:

		INSN_18322284D:

		INSN_183222873:

		INSN_183222893:

		INSN_1832228B3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akfbhccbb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 13) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 10 = 10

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
                goto INSN_183220E00
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local34 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183220E00:

		    if (boolean3 == False)
                goto INSN_183220E4A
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

		    INSN_183220E4A:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_183220F3B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_183220F3B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_183220F3B:

		if ( == 0)
            goto INSN_183221018
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local62 = 0

		if (int324 <= 0)
            goto INSN_183221018
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local62 += 1

		INSN_183221018:

		if ( == 0)
            goto INSN_183221087
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183221087
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183221087:

		if ( == 0)
            goto INSN_1832210AC
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1832210AC
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1832210AC:

		if ( == 0)
            goto INSN_1832210C1
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1832210C1:

		if ( == 0)
            goto INSN_18322116F
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_183221145
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183221145:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_18322116F:

		if ( == 0)
            goto INSN_183221297
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_1832211EC
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1832211EC:

		if (boolean14 == False)
            goto INSN_183221237
        endif
		ulong local112 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local112, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_183221237:

		if (boolean15 == False)
            goto INSN_18322124C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18322124C:

		if (boolean16 == False)
            goto INSN_183221297
        endif
		ulong local117 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local117, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_183221297:

		if ( == 0)
            goto INSN_1832212BA
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_1832212BA
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_1832212BA:

		if ( == 0)
            goto INSN_1832212CF
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_1832212CF:

		if ( == 0)
            goto INSN_1832213B1
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean13 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean14 = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		boolean15 = boolean22

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		boolean16 = boolean23

		if (boolean13 == False)
            goto INSN_183221323
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_183221323:

		if (boolean14 == False)
            goto INSN_183221348
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_183221348:

		if (boolean15 == False)
            goto INSN_183221362
        endif
		ulong local141 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local141, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_183221362:

		if (boolean16 == False)
            goto INSN_1832213A3
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant140

		INSN_1832213A3:

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean24

		INSN_1832213B1:

		if ( == 0)
            goto INSN_18322142D
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_18322142D
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18322142D:

		if ( == 0)
            goto INSN_183221470
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_183221470
        endif
		ulong local157 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local157, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_183221470:
		return


