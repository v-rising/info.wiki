Type: Snapshot_ikfdidi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikfdidi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>& buffer_RefinementstationRecipesBuffer)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 52 = 52
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local11 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local9 += 1
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local8, local13, 18) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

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
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184EC4C27
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EC4C27:

		    if (item == 0)
                goto INSN_184EC5004
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184EC4DE7
            endif
		    System.Object[] local45 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local45 == 0)
                goto INSN_184EC4C96
            endif

		    if (local45 == 0)
                goto INSN_184EC64BE
            endif

		    INSN_184EC4C96:
		    local45[0] = local45
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EC4CE7
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EC64DE
            endif

		    INSN_184EC4CE7:
		    local45[1] = castleAreaConnection_ChunkId2
		    ulong local48 = 0

		    if (local49 == 0)
                goto INSN_184EC4D39
            endif

		    if (local49 == 0)
                goto INSN_184EC64FE
            endif

		    INSN_184EC4D39:
		    local45[2] = local49

		    if (local51 == 0)
                goto INSN_184EC4D8C
            endif

		    if (local51 == 0)
                goto INSN_184EC651E
            endif

		    INSN_184EC4D8C:
		    local45[3] = local51

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184EC4DE7:
		    ulong local56 = 0
		    ulong local57 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local57, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184EC4FCA
            endif
		    System.Object[] local59 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local59 == 0)
                goto INSN_184EC4E78
            endif

		    if (local59 == 0)
                goto INSN_184EC653E
            endif

		    INSN_184EC4E78:
		    local59[0] = local59
		      = this.

		    if (local59 == 0)
                goto INSN_184EC4EC9
            endif

		    if (local59 == 0)
                goto INSN_184EC655E
            endif

		    INSN_184EC4EC9:
		    local59[1] = local59

		    if (local61 == 0)
                goto INSN_184EC4F18
            endif

		    if (local61 == 0)
                goto INSN_184EC657E
            endif

		    INSN_184EC4F18:
		    local59[2] = local61

		    if (local63 == 0)
                goto INSN_184EC4F6B
            endif

		    if (local63 == 0)
                goto INSN_184EC659E
            endif

		    INSN_184EC4F6B:
		    local59[3] = local63

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local59) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184EC4FCA:
		    ulong local67 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local67, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184EC5004:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184EC5107
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local77 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184EC5107
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local77 += 1

		System.Int32 length3 = .Length

		INSN_184EC5107:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local88 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184EC51EF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local88 += 1

		System.Int32 length6 = .Length

		INSN_184EC51EF:

		if ( == 0)
            goto INSN_184EC5263
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184EC5263
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184EC5263:

		if ( == 0)
            goto INSN_184EC52AC
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184EC52AC
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184EC52AC:

		if ( == 0)
            goto INSN_184EC52E9
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184EC52E9
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_184EC52E9:

		if ( == 0)
            goto INSN_184EC52FF
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184EC52FF:

		if ( == 0)
            goto INSN_184EC53B3
        endif
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_184EC5386
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184EC5386:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184EC53B3:
		ulong local125 = 0

		if ( == 0)
            goto INSN_184EC5904
        endif
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184EC5483
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184EC5483:

		if (boolean5 == False)
            goto INSN_184EC56BD
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local125 > health_MaxRecoveryHealth)
            goto INSN_184EC54A8
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184EC5650
        endif

		INSN_184EC54A8:
		System.Object[] local139 = new System.Object[4]

		if (local139 == 0)
            goto INSN_184EC54FC
        endif

		if (local139 == 0)
            goto INSN_184EC65BE
        endif

		INSN_184EC54FC:
		local139[0] = local139
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local139 == 0)
            goto INSN_184EC5551
        endif

		if (local139 == 0)
            goto INSN_184EC65EA
        endif

		INSN_184EC5551:
		local139[1] = local139

		if (local143 == 0)
            goto INSN_184EC55A3
        endif

		if (local143 == 0)
            goto INSN_184EC660A
        endif

		INSN_184EC55A3:
		local139[2] = local143

		if (local143 == 0)
            goto INSN_184EC55F5
        endif

		if (local143 == 0)
            goto INSN_184EC662A
        endif

		INSN_184EC55F5:
		local139[3] = local143

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local139) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184EC5650:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EC5663
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184EC5666
        endif

		INSN_184EC5663:

		INSN_184EC5666:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EC567A
        endif

		if (local125 <= 100000)
            goto INSN_184EC567D
        endif

		INSN_184EC567A:
		ulong local151 = 0

		INSN_184EC567D:
		ulong local153 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local151, local153, 100000, local154) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EC56BD:

		if (boolean5 == False)
            goto INSN_184EC56D2
        endif

		netBuffer.Write(local151) //(Double source)

		INSN_184EC56D2:

		if (boolean5 == False)
            goto INSN_184EC5904
        endif
		System.Single health_Value = this.Health_Value

		if (local125 > health_Value)
            goto INSN_184EC56EF
        endif

		if (health_Value <= 100000)
            goto INSN_184EC5897
        endif

		INSN_184EC56EF:
		System.Object[] local157 = new System.Object[4]

		if (local157 == 0)
            goto INSN_184EC5743
        endif

		if (local157 == 0)
            goto INSN_184EC664A
        endif

		INSN_184EC5743:
		local157[0] = local157
		System.Single health_Value2 = this.Health_Value

		if (local157 == 0)
            goto INSN_184EC5798
        endif

		if (local157 == 0)
            goto INSN_184EC6670
        endif

		INSN_184EC5798:
		local157[1] = local157

		if (local161 == 0)
            goto INSN_184EC57EA
        endif

		if (local161 == 0)
            goto INSN_184EC6690
        endif

		INSN_184EC57EA:
		local157[2] = local161

		if (local161 == 0)
            goto INSN_184EC583C
        endif

		if (local161 == 0)
            goto INSN_184EC66B0
        endif

		INSN_184EC583C:
		local157[3] = local161

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local157) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184EC5897:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EC58AA
        endif

		if (health_Value3 <= 100000)
            goto INSN_184EC58AD
        endif

		INSN_184EC58AA:

		INSN_184EC58AD:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EC58C1
        endif

		if (local125 <= 100000)
            goto INSN_184EC58C4
        endif

		INSN_184EC58C1:
		ulong local169 = 0

		INSN_184EC58C4:
		ulong local171 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local169, local171, 100000, local172) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EC5904:

		if ( == 0)
            goto INSN_184EC5940
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184EC5940
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184EC5940:

		if ( == 0)
            goto INSN_184EC5956
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184EC5956:

		if ( == 0)
            goto INSN_184EC5D98
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184EC5D98
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant365 <= 0xFFF)
            goto INSN_184EC5BB8
        endif
		System.Object[] local187 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local187[0] = local187
		local187[1] = local187
		local187[2] = local191



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikfdidi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> buffer_RefinementstationRecipesBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 18 = 18
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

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
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184EC3DDF
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local40 = 762

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EC3DDF:

		    if ( == 0)
                goto INSN_184EC3E28
            endif
		    ulong local45 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local45, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local48 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local48, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local51 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local51, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184EC3E28:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184EC3F1A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local58 = 763

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_184EC3F1A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local65 = 763

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local61 += 1

		INSN_184EC3F1A:

		if ( == 0)
            goto INSN_184EC3FF7
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local72 = 764

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local75 = 0

		if (int326 <= 0)
            goto INSN_184EC3FF7
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local79 = 764

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local75 += 1

		INSN_184EC3FF7:

		if ( == 0)
            goto INSN_184EC4065
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184EC4065
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local87 = 765

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC4065:

		if ( == 0)
            goto INSN_184EC408E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184EC408E
        endif
		ulong local94 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local94, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_184EC408E:

		if ( == 0)
            goto INSN_184EC40B2
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184EC40B2
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184EC40B2:

		if ( == 0)
            goto INSN_184EC40C6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_184EC40C6:

		if ( == 0)
            goto INSN_184EC4173
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_184EC4149
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local108 = 766

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC4149:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_184EC4173:

		if ( == 0)
            goto INSN_184EC429A
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_184EC41EE
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184EC41EE:

		if (boolean15 == False)
            goto INSN_184EC4239
        endif
		System.Int64 local133 = 2
		ulong local134 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local134, 100000, local133) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184EC4239:

		if (boolean16 == False)
            goto INSN_184EC424E
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EC424E:

		if ( == 0)
            goto INSN_184EC429A
        endif
		System.Int64 local139 = 2
		ulong local140 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local140, 100000, local139) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184EC429A:

		if ( == 0)
            goto INSN_184EC42BC
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EC42BC
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184EC42BC:

		if ( == 0)
            goto INSN_184EC42D0
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_184EC42D0:

		if ( == 0)
            goto INSN_184EC43F1
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local152 = 767

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local155 = 0

		if (int329 <= 0)
            goto INSN_184EC43F1
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local159 = 767

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local165 = 0
		System.Int64 local166 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local165, local166) //(Int32 min, Int32 max)
		ulong local169 = 0
		System.Int64 local170 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local169, local170) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local169) //(T elem)
		local155 += 1

		INSN_184EC43F1:

		if ( == 0)
            goto INSN_184EC4582
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.Refinementstation_Active = boolean26

		if (boolean21 == False)
            goto INSN_184EC445D
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		this.Refinementstation_CurrentRecipeGuid = int3214

		INSN_184EC445D:

		if (boolean22 == False)
            goto INSN_184EC44BC
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Refinementstation_InputInventoryEntity = networkId7
		System.Int64 local189 = 768

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC44BC:

		if (boolean23 == False)
            goto INSN_184EC451B
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Refinementstation_OutputInventoryEntity = networkId8
		System.Int64 local195 = 769

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC451B:

		if ( == 0)
            goto INSN_184EC4567
        endif
		System.Int64 local199 = 2
		ulong local200 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local200, 10000, local199) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Refinementstation_Progress = single4

		INSN_184EC4567:

		if ( == 0)
            goto INSN_184EC4582
        endif
		ulong local204 = 0
		System.Int32 4 = 4

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local204, 4) //(Int32 min, Int32 max)
		this.Refinementstation_Status = int3215

		INSN_184EC4582:

		if ( == 0)
            goto INSN_184EC45E3
        endif

		System.Int32 int3216 = netBuffer.ReadInt32()

		networkId8.Clear()

		if (int3216 <= 0)
            goto INSN_184EC45E3
        endif

		System.Int32 int3217 = netBuffer.ReadInt32()
		ulong local210 = 0

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		System.Int32 int3218 = networkId8.Add(local210) //(T elem)

		if (int3216 != 0)
            goto INSN_184EC45B0
        endif

		INSN_184EC45E3:

		if ( == 0)
            goto INSN_184EC46C7
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean23 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184EC4636
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single5

		INSN_184EC4636:

		if (boolean29 == False)
            goto INSN_184EC465B
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		INSN_184EC465B:

		if (boolean23 == False)
            goto INSN_184EC4675
        endif
		ulong local228 = 0
		System.Int32 3 = 3

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local228, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3219

		INSN_184EC4675:

		if ( == 0)
            goto INSN_184EC46B6
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant157

		INSN_184EC46B6:

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean32

		INSN_184EC46C7:

		if ( == 0)
            goto INSN_184EC46FB
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_184EC46FB
        endif
		ulong local237 = 0
		System.Int32 31 = 31

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local237, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3220

		INSN_184EC46FB:

		if ( == 0)
            goto INSN_184EC476C
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean34 == False)
            goto INSN_184EC476C
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId9
		System.Int64 local243 = 770

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC476C:

		if ( == 0)
            goto INSN_184EC47BA
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		if (boolean35 == False)
            goto INSN_184EC47BA
        endif
		ulong local250 = 0
		System.Int64 local251 = 255

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local250, local251) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3221

		INSN_184EC47BA:
		return


