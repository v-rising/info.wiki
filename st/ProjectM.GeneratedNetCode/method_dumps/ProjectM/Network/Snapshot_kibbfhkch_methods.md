Type: Snapshot_kibbfhkch


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kibbfhkch
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 54 = 54
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local11, 15) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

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
                goto INSN_18043787A
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18043787A:

		    if (item == 0)
                goto INSN_180437C59
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_180437A3B
            endif
		    System.Object[] local40 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local40 == 0)
                goto INSN_1804378EA
            endif

		    if (local40 == 0)
                goto INSN_180438FA8
            endif

		    INSN_1804378EA:
		    local40[0] = local40
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18043793B
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_180438FC8
            endif

		    INSN_18043793B:
		    local40[1] = castleAreaConnection_ChunkId2
		    ulong local43 = 0

		    if (local44 == 0)
                goto INSN_18043798D
            endif

		    if (local44 == 0)
                goto INSN_180438FE8
            endif

		    INSN_18043798D:
		    local40[2] = local44

		    if (local46 == 0)
                goto INSN_1804379E0
            endif

		    if (local46 == 0)
                goto INSN_180439008
            endif

		    INSN_1804379E0:
		    local40[3] = local46

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local40) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_180437A3B:
		    ulong local51 = 0
		    ulong local52 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local52, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_180437C1F
            endif
		    System.Object[] local54 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local54 == 0)
                goto INSN_180437ACD
            endif

		    if (local54 == 0)
                goto INSN_180439028
            endif

		    INSN_180437ACD:
		    local54[0] = local54
		      = this.

		    if (local54 == 0)
                goto INSN_180437B1E
            endif

		    if (local54 == 0)
                goto INSN_180439048
            endif

		    INSN_180437B1E:
		    local54[1] = local54

		    if (local56 == 0)
                goto INSN_180437B6D
            endif

		    if (local56 == 0)
                goto INSN_180439068
            endif

		    INSN_180437B6D:
		    local54[2] = local56

		    if (local58 == 0)
                goto INSN_180437BC0
            endif

		    if (local58 == 0)
                goto INSN_180439088
            endif

		    INSN_180437BC0:
		    local54[3] = local58

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local54) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_180437C1F:
		    ulong local62 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local62, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_180437C59:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_180437D57
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local72 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_180437D57
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local72 += 1

		System.Int32 length3 = .Length

		INSN_180437D57:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local83 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_180437E3F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local83 += 1

		System.Int32 length6 = .Length

		INSN_180437E3F:

		if ( == 0)
            goto INSN_180437EB4
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_180437EB4
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_180437EB4:

		if ( == 0)
            goto INSN_180437EFD
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_180437EFD
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_180437EFD:

		if ( == 0)
            goto INSN_180437F3A
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_180437F3A
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_180437F3A:

		if ( == 0)
            goto INSN_180437F50
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_180437F50:

		if ( == 0)
            goto INSN_180438005
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_180437FD8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_180437FD8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_180438005:
		ulong local120 = 0

		if ( == 0)
            goto INSN_18043855D
        endif
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_1804380D5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1804380D5:

		if (boolean5 == False)
            goto INSN_180438313
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local120 > health_MaxRecoveryHealth)
            goto INSN_1804380FB
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1804382A4
        endif

		INSN_1804380FB:
		System.Object[] local134 = new System.Object[4]

		if (local134 == 0)
            goto INSN_180438150
        endif

		if (local134 == 0)
            goto INSN_1804390A8
        endif

		INSN_180438150:
		local134[0] = local134
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local134 == 0)
            goto INSN_1804381A5
        endif

		if (local134 == 0)
            goto INSN_1804390D4
        endif

		INSN_1804381A5:
		local134[1] = local134

		if (local138 == 0)
            goto INSN_1804381F7
        endif

		if (local138 == 0)
            goto INSN_1804390F4
        endif

		INSN_1804381F7:
		local134[2] = local138

		if (local138 == 0)
            goto INSN_180438249
        endif

		if (local138 == 0)
            goto INSN_180439114
        endif

		INSN_180438249:
		local134[3] = local138

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local134) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1804382A4:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1804382B8
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_1804382BC
        endif

		INSN_1804382B8:

		INSN_1804382BC:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1804382CF
        endif

		if (local120 <= 100000)
            goto INSN_1804382D2
        endif

		INSN_1804382CF:
		ulong local146 = 0

		INSN_1804382D2:
		ulong local148 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local146, local148, 100000, local149) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_180438313:

		if (boolean5 == False)
            goto INSN_180438328
        endif

		netBuffer.Write(local146) //(Double source)

		INSN_180438328:

		if (boolean5 == False)
            goto INSN_18043855D
        endif
		System.Single health_Value = this.Health_Value

		if (local120 > health_Value)
            goto INSN_180438345
        endif

		if (health_Value <= 100000)
            goto INSN_1804384EE
        endif

		INSN_180438345:
		System.Object[] local152 = new System.Object[4]

		if (local152 == 0)
            goto INSN_18043839A
        endif

		if (local152 == 0)
            goto INSN_180439134
        endif

		INSN_18043839A:
		local152[0] = local152
		System.Single health_Value2 = this.Health_Value

		if (local152 == 0)
            goto INSN_1804383EF
        endif

		if (local152 == 0)
            goto INSN_18043915A
        endif

		INSN_1804383EF:
		local152[1] = local152

		if (local156 == 0)
            goto INSN_180438441
        endif

		if (local156 == 0)
            goto INSN_18043917A
        endif

		INSN_180438441:
		local152[2] = local156

		if (local156 == 0)
            goto INSN_180438493
        endif

		if (local156 == 0)
            goto INSN_18043919A
        endif

		INSN_180438493:
		local152[3] = local156

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local152) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1804384EE:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_180438502
        endif

		if (health_Value3 <= 100000)
            goto INSN_180438506
        endif

		INSN_180438502:

		INSN_180438506:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_180438519
        endif

		if (local120 <= 100000)
            goto INSN_18043851C
        endif

		INSN_180438519:
		ulong local164 = 0

		INSN_18043851C:
		ulong local166 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local164, local166, 100000, local167) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18043855D:

		if ( == 0)
            goto INSN_180438573
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_180438573:

		if ( == 0)
            goto INSN_180438D07
        endif
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

		[instruction error - managed method being called is null]
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18043897B
        endif
		System.Single servantCoffinstation_BloodQuality = this.ServantCoffinstation_BloodQuality

		if (local120 > servantCoffinstation_BloodQuality)
            goto INSN_18043875B
        endif

		if (servantCoffinstation_BloodQuality <= 100)
            goto INSN_18043890C
        endif

		INSN_18043875B:
		System.Object[] local195 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID

		if (local195 == 0)
            goto INSN_1804387B2
        endif

		if (local195 == 0)
            goto INSN_1804391BA
        endif

		INSN_1804387B2:
		local195[0] = local195
		System.Single servantCoffinstation_BloodQuality2 = this.ServantCoffinstation_BloodQuality

		if (local195 == 0)
            goto INSN_180438807
        endif

		if (local195 == 0)
            goto INSN_1804391E0
        endif

		INSN_180438807:
		local195[1] = local195



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kibbfhkch
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 15) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_180436B30
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local36 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_180436B30:

		    if (boolean3 == False)
                goto INSN_180436B7A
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

		    INSN_180436B7A:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_180436C6B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_180436C6B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_180436C6B:

		if ( == 0)
            goto INSN_180436D48
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local64 = 0

		if (int324 <= 0)
            goto INSN_180436D48
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local64 += 1

		INSN_180436D48:

		if ( == 0)
            goto INSN_180436DB7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_180436DB7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180436DB7:

		if ( == 0)
            goto INSN_180436DE1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_180436DE1
        endif
		ulong local81 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local81, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_180436DE1:

		if ( == 0)
            goto INSN_180436E06
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_180436E06
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_180436E06:

		if ( == 0)
            goto INSN_180436E1B
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_180436E1B:

		if ( == 0)
            goto INSN_180436EC9
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_180436E9F
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180436E9F:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_180436EC9:

		if ( == 0)
            goto INSN_180436FF1
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_180436F46
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_180436F46:

		if (boolean15 == False)
            goto INSN_180436F91
        endif
		ulong local119 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local119, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_180436F91:

		if (boolean16 == False)
            goto INSN_180436FA6
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_180436FA6:

		if (boolean17 == False)
            goto INSN_180436FF1
        endif
		ulong local124 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local124, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_180436FF1:

		if ( == 0)
            goto INSN_180437006
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_180437006:

		if ( == 0)
            goto INSN_1804372B1
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean14 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean15 = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		boolean16 = boolean22

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		boolean17 = boolean23

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean14 == False)
            goto INSN_180437103
        endif
		ulong local153 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local153, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.ServantCoffinstation_BloodQuality = single4

		INSN_180437103:

		if (boolean15 == False)
            goto INSN_180437162
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ServantCoffinstation_ConnectedServant = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180437162:

		if (boolean16 == False)
            goto INSN_18043717E
        endif
		ulong local162 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local162, 0x7FFFE) //(Int32 min, Int32 max)
		this.ServantCoffinstation_ConnectedServantState = int329

		INSN_18043717E:

		if (boolean17 == False)
            goto INSN_180437191
        endif

		System.Int32 int3210 = netBuffer.ReadInt32()
		this.ServantCoffinstation_ConvertFromUnit = int3210

		INSN_180437191:

		if ( == 0)
            goto INSN_1804371E1
        endif
		ulong local166 = 0

		System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local166, 86400, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.ServantCoffinstation_ConvertionProgress = single5

		INSN_1804371E1:

		if ( == 0)
            goto INSN_1804371F6
        endif

		System.Int32 int3211 = netBuffer.ReadInt32()
		this.ServantCoffinstation_ConvertToUnit = int3211

		INSN_1804371F6:

		if ( == 0)
            goto INSN_18043720B
        endif

		System.Int32 int3212 = netBuffer.ReadInt32()
		this.ServantCoffinstation_Injury = int3212

		INSN_18043720B:

		if ( == 0)
            goto INSN_180437222
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_180437222:

		if ( == 0)
            goto INSN_180437237
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.ServantCoffinstation_ServantEyeColorIndex = byte2

		INSN_180437237:

		if ( == 0)
            goto INSN_18043727A
        endif

		Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		this.ServantCoffinstation_ServantName = constant165
		  = fixedString64.
		this. = local166
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.ServantCoffinstation_ServantName.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.ServantCoffinstation_ServantName.bytes.offset0032.byte0014 = byte00142

		INSN_18043727A:

		if ( == 0)
            goto INSN_180437292
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.ServantCoffinstation_ServantSeed = byte3

		INSN_180437292:

		if ( == 0)
            goto INSN_1804372B1
        endif
		ulong local184 = 0
		System.Int32 9 = 9

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local184, 9) //(Int32 min, Int32 max)
		this.ServantCoffinstation_State = int3213

		INSN_1804372B1:

		if ( == 0)
            goto INSN_1804373A5
        endif

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean16 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean17 = boolean35

		if (boolean32 == False)
            goto INSN_180437308
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single6

		INSN_180437308:

		if (boolean33 == False)
            goto INSN_180437333
        endif

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single7

		System.Single single8 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single8

		INSN_180437333:

		if (boolean16 == False)
            goto INSN_180437350
        endif
		ulong local201 = 0
		System.Int32 3 = 3

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local201, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3214

		INSN_180437350:

		if (boolean17 == False)
            goto INSN_180437394
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant182

		INSN_180437394:

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean36

		INSN_1804373A5:

		if ( == 0)
            goto INSN_1804373E2
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean37 == False)
            goto INSN_1804373E2
        endif
		ulong local210 = 0
		System.Int32 31 = 31

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local210, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3215

		INSN_1804373E2:

		if ( == 0)
            goto INSN_180437454
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		if (boolean38 == False)
            goto INSN_180437454
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_180437454:

		if ( == 0)
            goto INSN_1804374A3
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		if (boolean39 == False)
            goto INSN_1804374A3
        endif
		ulong local222 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local222, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3216

		INSN_1804374A3:
		return


