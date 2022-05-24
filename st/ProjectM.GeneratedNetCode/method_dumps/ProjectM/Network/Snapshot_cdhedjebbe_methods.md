Type: Snapshot_cdhedjebbe


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdhedjebbe
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 45 = 45
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 16) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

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
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1835C8A2E
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835C8A2E:

		    if (item == 0)
                goto INSN_1835C8DFD
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1835C8BE7
            endif
		    System.Object[] local41 = new System.Object[4]

		    if (local41 == 0)
                goto INSN_1835C8A9C
            endif

		    if (local41 == 0)
                goto INSN_1835C9A14
            endif

		    INSN_1835C8A9C:
		    local41[0] = local41
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C8AEB
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C9A34
            endif

		    INSN_1835C8AEB:
		    local41[1] = castleAreaConnection_ChunkId2
		    ulong local44 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C8B3B
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C9A54
            endif

		    INSN_1835C8B3B:
		    local41[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C8B8C
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C9A74
            endif

		    INSN_1835C8B8C:
		    local41[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1835C8BE7:
		    ulong local49 = 0
		    ulong local50 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local50, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1835C8DC3
            endif
		    System.Object[] local52 = new System.Object[4]

		    if (local52 == 0)
                goto INSN_1835C8C77
            endif

		    if (local52 == 0)
                goto INSN_1835C9A94
            endif

		    INSN_1835C8C77:
		    local52[0] = local52
		      = this.

		    if (local52 == 0)
                goto INSN_1835C8CC6
            endif

		    if (local52 == 0)
                goto INSN_1835C9AB4
            endif

		    INSN_1835C8CC6:
		    local52[1] = local52

		    if (local52 == 0)
                goto INSN_1835C8D13
            endif

		    if (local52 == 0)
                goto INSN_1835C9AD4
            endif

		    INSN_1835C8D13:
		    local52[2] = local52

		    if (local52 == 0)
                goto INSN_1835C8D64
            endif

		    if (local52 == 0)
                goto INSN_1835C9AF4
            endif

		    INSN_1835C8D64:
		    local52[3] = local52

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local52) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1835C8DC3:
		    ulong local57 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local57, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1835C8DFD:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1835C8EEF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local66 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835C8EEF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local66 += 1

		System.Int32 length3 = .Length

		INSN_1835C8EEF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local74 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1835C8FCF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local74 += 1

		System.Int32 length6 = .Length

		INSN_1835C8FCF:
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1835C9042
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1835C9042:
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1835C9089
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1835C9089:
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1835C90C4
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_1835C90C4:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_1835C915F
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1835C915F:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_1835C925C
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1835C925C:
		ulong local123 = 0

		if (boolean5 == False)
            goto INSN_1835C9495
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local123 > health_MaxRecoveryHealth)
            goto INSN_1835C9285
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1835C9428
        endif

		INSN_1835C9285:
		System.Object[] local125 = new System.Object[4]

		if (local125 == 0)
            goto INSN_1835C92DA
        endif

		if (local125 == 0)
            goto INSN_1835C9B14
        endif

		INSN_1835C92DA:
		local125[0] = local125

		if (local125 == 0)
            goto INSN_1835C932D
        endif

		if (local125 == 0)
            goto INSN_1835C9B40
        endif

		INSN_1835C932D:
		local125[1] = local125

		if (local125 == 0)
            goto INSN_1835C937D
        endif

		if (local125 == 0)
            goto INSN_1835C9B60
        endif

		INSN_1835C937D:
		local125[2] = local125

		if (local125 == 0)
            goto INSN_1835C93CD
        endif

		if (local125 == 0)
            goto INSN_1835C9B80
        endif

		INSN_1835C93CD:
		local125[3] = local125

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local125) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1835C9428:
		local127 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1835C943B
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1835C943E
        endif

		INSN_1835C943B:

		INSN_1835C943E:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1835C9452
        endif

		if (local123 <= 100000)
            goto INSN_1835C9455
        endif

		INSN_1835C9452:
		ulong local134 = 0

		INSN_1835C9455:
		ulong local136 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local134, local136, 100000, local137) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835C9495:

		if (boolean5 == False)
            goto INSN_1835C94AA
        endif

		netBuffer.Write(local134) //(Double source)

		INSN_1835C94AA:

		if (boolean5 == False)
            goto INSN_1835C96D7
        endif
		System.Single health_Value = this.Health_Value

		if (local123 > health_Value)
            goto INSN_1835C94C7
        endif

		if (health_Value <= 100000)
            goto INSN_1835C966A
        endif

		INSN_1835C94C7:
		System.Object[] local140 = new System.Object[4]

		if (local140 == 0)
            goto INSN_1835C951C
        endif

		if (local140 == 0)
            goto INSN_1835C9BA0
        endif

		INSN_1835C951C:
		local140[0] = local140

		if (local140 == 0)
            goto INSN_1835C956F
        endif

		if (local140 == 0)
            goto INSN_1835C9BC6
        endif

		INSN_1835C956F:
		local140[1] = local140

		if (local140 == 0)
            goto INSN_1835C95BF
        endif

		if (local140 == 0)
            goto INSN_1835C9BE6
        endif

		INSN_1835C95BF:
		local140[2] = local140

		if (local140 == 0)
            goto INSN_1835C960F
        endif

		if (local140 == 0)
            goto INSN_1835C9C06
        endif

		INSN_1835C960F:
		local140[3] = local140

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local140) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1835C966A:
		local142 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835C967D
        endif

		if (health_Value2 <= 100000)
            goto INSN_1835C9680
        endif

		INSN_1835C967D:

		INSN_1835C9680:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835C9694
        endif

		if (local123 <= 100000)
            goto INSN_1835C9697
        endif

		INSN_1835C9694:
		ulong local149 = 0

		INSN_1835C9697:
		ulong local151 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local149, local151, 100000, local152) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835C96D7:
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1835C9711
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_1835C9711:
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1835C9799
        endif
		ProjectM.Network.NetworkId respawnPoint_RespawnPointOwner = this.RespawnPoint_RespawnPointOwner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, respawnPoint_RespawnPointOwner) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1835C9799:
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		boolean5 = boolean6
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		boolean5 = boolean6

		netBuffer.Write(boolean6) //(Boolean value)

		netBuffer.Write(boolean6) //(Boolean value)
		boolean6 = boolean5

		netBuffer.Write(boolean6) //(Boolean value)
		boolean6 = boolean5

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_1835C9841
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1835C9841:

		if (boolean6 == False)
            goto INSN_1835C9866
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1835C9866:

		if (boolean5 == False)
            goto INSN_1835C9887
        endif
		System.Int32 3 = 3

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1835C9887:

		if (boolean5 == False)
            goto INSN_1835C98C0
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1835C98C0:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 42 = 42

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_1835C9915
        endif
		System.Int32 31 = 31

		System.Int32 int326 = netBuffer.WriteRangedInteger()

		INSN_1835C9915:
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		int325 = int326

		netBuffer.Write(int326) //(Boolean value)

		if (int325 == 0)
            goto INSN_1835C9988
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_1835C9988:
		System.Int32 44 = 44

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_1835C99D4
        endif

		System.Int32 int327 = netBuffer.WriteRangedInteger()

		INSN_1835C99D4:
		return
		throw new System.NullReferenceException()

		INSN_1835C9A14:

		INSN_1835C9A34:

		INSN_1835C9A54:

		INSN_1835C9A74:

		INSN_1835C9A94:

		INSN_1835C9AB4:

		INSN_1835C9AD4:

		INSN_1835C9AF4:

		INSN_1835C9B14:

		INSN_1835C9B40:

		INSN_1835C9B60:

		INSN_1835C9B80:

		INSN_1835C9BA0:

		INSN_1835C9BC6:

		INSN_1835C9BE6:

		INSN_1835C9C06:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdhedjebbe
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 16 = 16
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 16) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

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
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
                goto INSN_1835C7F3F
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local37 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835C7F3F:

		    if (boolean3 == False)
                goto INSN_1835C7F89
            endif
		    ulong local40 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local40, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local43 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local43, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local46 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local46, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_1835C7F89:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1835C807B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1835C807B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1835C807B:

		if ( == 0)
            goto INSN_1835C8158
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local65 = 0

		if (int324 <= 0)
            goto INSN_1835C8158
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local65 += 1

		INSN_1835C8158:

		if ( == 0)
            goto INSN_1835C81C7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1835C81C7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C81C7:

		if ( == 0)
            goto INSN_1835C81F1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1835C81F1
        endif
		ulong local82 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local82, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_1835C81F1:

		if ( == 0)
            goto INSN_1835C8216
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1835C8216
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1835C8216:

		if ( == 0)
            goto INSN_1835C822B
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_1835C822B:

		if ( == 0)
            goto INSN_1835C82D9
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_1835C82AF
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C82AF:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_1835C82D9:

		if ( == 0)
            goto INSN_1835C8401
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_1835C8356
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1835C8356:

		if (boolean15 == False)
            goto INSN_1835C83A1
        endif
		ulong local120 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local120, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1835C83A1:

		if (boolean16 == False)
            goto INSN_1835C83B6
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1835C83B6:

		if (boolean17 == False)
            goto INSN_1835C8401
        endif
		ulong local125 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local125, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1835C8401:

		if ( == 0)
            goto INSN_1835C8424
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835C8424
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_1835C8424:

		if ( == 0)
            goto INSN_1835C8439
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_1835C8439:

		if ( == 0)
            goto INSN_1835C84A8
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_1835C84A8
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.RespawnPoint_RespawnPointOwner = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C84A8:

		if ( == 0)
            goto INSN_1835C858A
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		boolean16 = boolean24

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean17 = boolean25

		if (boolean22 == False)
            goto INSN_1835C84FC
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1835C84FC:

		if (boolean23 == False)
            goto INSN_1835C8521
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1835C8521:

		if (boolean16 == False)
            goto INSN_1835C853B
        endif
		ulong local156 = 0
		System.Int32 3 = 3

		System.Int32 int329 = netBuffer.ReadRangedInteger(local156, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int329

		INSN_1835C853B:

		if (boolean17 == False)
            goto INSN_1835C857C
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant157

		INSN_1835C857C:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_1835C858A:

		if ( == 0)
            goto INSN_1835C85C1
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1835C85C1
        endif
		ulong local165 = 0
		System.Int32 31 = 31

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local165, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3210

		INSN_1835C85C1:

		if ( == 0)
            goto INSN_1835C8630
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_1835C8630
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C8630:

		if ( == 0)
            goto INSN_1835C8676
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_1835C8676
        endif
		ulong local177 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local177, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3211

		INSN_1835C8676:
		return


