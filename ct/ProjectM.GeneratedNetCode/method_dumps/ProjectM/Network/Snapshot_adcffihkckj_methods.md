Type: Snapshot_adcffihkckj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adcffihkckj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 40 = 40
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 14) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 13 = 13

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
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184D81035
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D81035:

		    if (item == 0)
                goto INSN_184D81413
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184D811F8
            endif
		    System.Object[] local40 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local40 == 0)
                goto INSN_184D810A5
            endif

		    if (local40 == 0)
                goto INSN_184D823FC
            endif

		    INSN_184D810A5:
		    local40[0] = local40
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D810F7
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D8241C
            endif

		    INSN_184D810F7:
		    local40[1] = castleAreaConnection_ChunkId2
		    ulong local43 = 0

		    if (local44 == 0)
                goto INSN_184D81149
            endif

		    if (local44 == 0)
                goto INSN_184D8243C
            endif

		    INSN_184D81149:
		    local40[2] = local44

		    if (local46 == 0)
                goto INSN_184D8119C
            endif

		    if (local46 == 0)
                goto INSN_184D8245C
            endif

		    INSN_184D8119C:
		    local40[3] = local46

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local40) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184D811F8:
		    ulong local51 = 0
		    ulong local52 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local52, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184D813DA
            endif
		    System.Object[] local54 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local54 == 0)
                goto INSN_184D81287
            endif

		    if (local54 == 0)
                goto INSN_184D8247C
            endif

		    INSN_184D81287:
		    local54[0] = local54
		      = this.

		    if (local54 == 0)
                goto INSN_184D812D9
            endif

		    if (local54 == 0)
                goto INSN_184D8249C
            endif

		    INSN_184D812D9:
		    local54[1] = local54

		    if (local56 == 0)
                goto INSN_184D81328
            endif

		    if (local56 == 0)
                goto INSN_184D824BC
            endif

		    INSN_184D81328:
		    local54[2] = local56

		    if (local58 == 0)
                goto INSN_184D8137B
            endif

		    if (local58 == 0)
                goto INSN_184D824DC
            endif

		    INSN_184D8137B:
		    local54[3] = local58

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local54) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184D813DA:
		    ulong local62 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local62, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184D81413:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184D81510
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local72 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184D81510
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local72 += 1

		System.Int32 length3 = .Length

		INSN_184D81510:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local84 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_184D81600
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local84 += 1

		System.Int32 length6 = .Length

		INSN_184D81600:

		if ( == 0)
            goto INSN_184D81674
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184D81674
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184D81674:

		if ( == 0)
            goto INSN_184D816B2
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184D816B2
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_184D816B2:

		if ( == 0)
            goto INSN_184D816C9
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184D816C9:

		if ( == 0)
            goto INSN_184D81781
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184D81751
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184D81751:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184D81781:

		if ( == 0)
            goto INSN_184D81CEF
        endif
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184D81857
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184D81857:
		ulong local130 = 0

		if (boolean5 == False)
            goto INSN_184D81A9E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local130 > health_MaxRecoveryHealth)
            goto INSN_184D81881
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184D81A31
        endif

		INSN_184D81881:
		System.Object[] local132 = new System.Object[4]

		if (local132 == 0)
            goto INSN_184D818DB
        endif

		if (local132 == 0)
            goto INSN_184D824FC
        endif

		INSN_184D818DB:
		local132[0] = local132
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local132 == 0)
            goto INSN_184D81931
        endif

		if (local132 == 0)
            goto INSN_184D82528
        endif

		INSN_184D81931:
		local132[1] = local132

		if (local136 == 0)
            goto INSN_184D81983
        endif

		if (local136 == 0)
            goto INSN_184D82548
        endif

		INSN_184D81983:
		local132[2] = local136

		if (local136 == 0)
            goto INSN_184D819D5
        endif

		if (local136 == 0)
            goto INSN_184D82568
        endif

		INSN_184D819D5:
		local132[3] = local136

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local132) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184D81A31:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184D81A44
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184D81A47
        endif

		INSN_184D81A44:

		INSN_184D81A47:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184D81A5B
        endif

		if (local130 <= 100000)
            goto INSN_184D81A5E
        endif

		INSN_184D81A5B:
		ulong local144 = 0

		INSN_184D81A5E:
		ulong local146 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local144, local146, 100000, local147) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D81A9E:

		if (boolean5 == False)
            goto INSN_184D81AB4
        endif

		netBuffer.Write(local144) //(Double source)

		INSN_184D81AB4:

		if (boolean5 == False)
            goto INSN_184D81CEF
        endif
		System.Single health_Value = this.Health_Value

		if (local130 > health_Value)
            goto INSN_184D81AD2
        endif

		if (health_Value <= 100000)
            goto INSN_184D81C82
        endif

		INSN_184D81AD2:
		System.Object[] local150 = new System.Object[4]

		if (local150 == 0)
            goto INSN_184D81B2C
        endif

		if (local150 == 0)
            goto INSN_184D82588
        endif

		INSN_184D81B2C:
		local150[0] = local150
		System.Single health_Value2 = this.Health_Value

		if (local150 == 0)
            goto INSN_184D81B82
        endif

		if (local150 == 0)
            goto INSN_184D825AE
        endif

		INSN_184D81B82:
		local150[1] = local150

		if (local154 == 0)
            goto INSN_184D81BD4
        endif

		if (local154 == 0)
            goto INSN_184D825CE
        endif

		INSN_184D81BD4:
		local150[2] = local154

		if (local154 == 0)
            goto INSN_184D81C26
        endif

		if (local154 == 0)
            goto INSN_184D825EE
        endif

		INSN_184D81C26:
		local150[3] = local154

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local150) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184D81C82:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D81C95
        endif

		if (health_Value3 <= 100000)
            goto INSN_184D81C98
        endif

		INSN_184D81C95:

		INSN_184D81C98:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D81CAC
        endif

		if (local130 <= 100000)
            goto INSN_184D81CAF
        endif

		INSN_184D81CAC:
		ulong local162 = 0

		INSN_184D81CAF:
		ulong local164 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local162, local164, 100000, local165) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D81CEF:

		if ( == 0)
            goto INSN_184D81D06
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184D81D06:

		if ( == 0)
            goto INSN_184D82141
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184D82141
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant349 <= 0xFFF)
            goto INSN_184D81F68
        endif
		System.Object[] local176 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local176[0] = local176
		local176[1] = local176
		local176[2] = local180
		local176[3] = local182

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local176) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_184D81F68:
		ulong local188 = 0

		System.Int32 int324 = netBuffer.WriteRangedInteger(local188, True, True) //(Int32 min, Int32 max, Int32 value)

		if (boolean5 <= True)
            goto INSN_184D820F0
        endif
		System.Object[] local190 = new System.Object[4]
		local190[0] = local190



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adcffihkckj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local6, local8, 14) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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
                goto INSN_184D80465
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D80465:

		    if ( == 0)
                goto INSN_184D804AE
            endif
		    ulong local38 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local38, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local41 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local41, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local44 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local44, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184D804AE:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184D805AA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local53 = 0

		if (int324 <= 0)
            goto INSN_184D805AA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local53 += 1

		INSN_184D805AA:

		if ( == 0)
            goto INSN_184D80687
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local65 = 0

		if (int326 <= 0)
            goto INSN_184D80687
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local65 += 1

		INSN_184D80687:

		if ( == 0)
            goto INSN_184D806F6
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184D806F6
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D806F6:

		if ( == 0)
            goto INSN_184D8071B
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184D8071B
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184D8071B:

		if ( == 0)
            goto INSN_184D80730
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184D80730:

		if ( == 0)
            goto INSN_184D807DE
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184D807B4
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D807B4:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_184D807DE:

		if ( == 0)
            goto INSN_184D80906
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_184D8085A
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184D8085A:

		if (boolean14 == False)
            goto INSN_184D808A5
        endif
		ulong local115 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local115, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184D808A5:

		if (boolean15 == False)
            goto INSN_184D808BA
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184D808BA:

		if ( == 0)
            goto INSN_184D80906
        endif
		ulong local120 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local120, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184D80906:

		if ( == 0)
            goto INSN_184D8091B
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean18

		INSN_184D8091B:

		if ( == 0)
            goto INSN_184D80A41
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local130 = 0

		if (int328 <= 0)
            goto INSN_184D80A41
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int329 = netBuffer.ReadInt32()
		ulong local139 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local139, 0xFFF) //(Int32 min, Int32 max)
		ulong local142 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local142, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int3212 = netBuffer.Add(local142) //(T elem)
		local130 += 1

		INSN_184D80A41:

		if ( == 0)
            goto INSN_184D80A8B
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184D80A8B
        endif

		Unity.Collections.FixedString64 fixedString64 = netBuffer.ReadFixedString64()
		this.NameableInteractable_Name = constant139
		  = fixedString64.
		this. = local120
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.NameableInteractable_Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.NameableInteractable_Name.bytes.offset0032.byte0014 = byte00142

		INSN_184D80A8B:

		if ( == 0)
            goto INSN_184D80B7F
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_184D80AE2
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184D80AE2:

		if (boolean21 == False)
            goto INSN_184D80B0D
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184D80B0D:

		if (boolean22 == False)
            goto INSN_184D80B2A
        endif
		ulong local166 = 0
		System.Int32 3 = 3

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local166, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3213

		INSN_184D80B2A:

		if ( == 0)
            goto INSN_184D80B6E
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant152

		INSN_184D80B6E:

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean24

		INSN_184D80B7F:

		if ( == 0)
            goto INSN_184D80BF9
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_184D80BF9
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D80BF9:

		if ( == 0)
            goto INSN_184D80C48
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_184D80C48
        endif
		ulong local182 = 0

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local182, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3214

		INSN_184D80C48:
		return


