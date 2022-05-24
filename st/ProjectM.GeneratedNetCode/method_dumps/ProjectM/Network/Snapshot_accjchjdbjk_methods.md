Type: Snapshot_accjchjdbjk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_accjchjdbjk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>& buffer_RefinementstationRecipesBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>& buffer_SpawnedUnitsBuffer)
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 50 = 50
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local12 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local10 += 1
		ulong local14 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local9, local14, 19) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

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
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1837F3DAF
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1837F3DAF:

		    if (item == 0)
                goto INSN_1837F418C
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1837F3F6F
            endif
		    System.Object[] local47 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local47 == 0)
                goto INSN_1837F3E1E
            endif

		    if (local47 == 0)
                goto INSN_1837F5624
            endif

		    INSN_1837F3E1E:
		    local47[0] = local47
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837F3E6F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837F5644
            endif

		    INSN_1837F3E6F:
		    local47[1] = castleAreaConnection_ChunkId2
		    ulong local50 = 0

		    if (local51 == 0)
                goto INSN_1837F3EC1
            endif

		    if (local51 == 0)
                goto INSN_1837F5664
            endif

		    INSN_1837F3EC1:
		    local47[2] = local51

		    if (local53 == 0)
                goto INSN_1837F3F14
            endif

		    if (local53 == 0)
                goto INSN_1837F5684
            endif

		    INSN_1837F3F14:
		    local47[3] = local53

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local47) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1837F3F6F:
		    ulong local58 = 0
		    ulong local59 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local59, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1837F4152
            endif
		    System.Object[] local61 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local61 == 0)
                goto INSN_1837F4000
            endif

		    if (local61 == 0)
                goto INSN_1837F56A4
            endif

		    INSN_1837F4000:
		    local61[0] = local61
		      = this.

		    if (local61 == 0)
                goto INSN_1837F4051
            endif

		    if (local61 == 0)
                goto INSN_1837F56C4
            endif

		    INSN_1837F4051:
		    local61[1] = local61

		    if (local63 == 0)
                goto INSN_1837F40A0
            endif

		    if (local63 == 0)
                goto INSN_1837F56E4
            endif

		    INSN_1837F40A0:
		    local61[2] = local63

		    if (local65 == 0)
                goto INSN_1837F40F3
            endif

		    if (local65 == 0)
                goto INSN_1837F5704
            endif

		    INSN_1837F40F3:
		    local61[3] = local65

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local61) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1837F4152:
		    ulong local69 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local69, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1837F418C:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1837F4297
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local79 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1837F4297
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local79 += 1

		System.Int32 length3 = .Length

		INSN_1837F4297:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local90 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1837F437F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local90 += 1

		System.Int32 length6 = .Length

		INSN_1837F437F:

		if ( == 0)
            goto INSN_1837F43F3
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1837F43F3
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1837F43F3:

		if ( == 0)
            goto INSN_1837F443C
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1837F443C
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1837F443C:

		if ( == 0)
            goto INSN_1837F4479
        endif
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1837F4479
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_1837F4479:

		if ( == 0)
            goto INSN_1837F448F
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_1837F448F:

		if ( == 0)
            goto INSN_1837F4543
        endif
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_1837F4516
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1837F4516:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_1837F4543:
		ulong local127 = 0

		if ( == 0)
            goto INSN_1837F4AA0
        endif
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_1837F4613
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1837F4613:

		if (boolean5 == False)
            goto INSN_1837F4853
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local127 > health_MaxRecoveryHealth)
            goto INSN_1837F4638
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1837F47E6
        endif

		INSN_1837F4638:
		System.Object[] local141 = new System.Object[4]

		if (local141 == 0)
            goto INSN_1837F4692
        endif

		if (local141 == 0)
            goto INSN_1837F5724
        endif

		INSN_1837F4692:
		local141[0] = local141
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local141 == 0)
            goto INSN_1837F46E7
        endif

		if (local141 == 0)
            goto INSN_1837F5750
        endif

		INSN_1837F46E7:
		local141[1] = local141

		if (local145 == 0)
            goto INSN_1837F4739
        endif

		if (local145 == 0)
            goto INSN_1837F5770
        endif

		INSN_1837F4739:
		local141[2] = local145

		if (local145 == 0)
            goto INSN_1837F478B
        endif

		if (local145 == 0)
            goto INSN_1837F5790
        endif

		INSN_1837F478B:
		local141[3] = local145

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local141) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1837F47E6:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1837F47F9
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_1837F47FC
        endif

		INSN_1837F47F9:

		INSN_1837F47FC:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1837F4810
        endif

		if (local127 <= 100000)
            goto INSN_1837F4813
        endif

		INSN_1837F4810:
		ulong local153 = 0

		INSN_1837F4813:
		ulong local155 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local153, local155, 100000, local156) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1837F4853:

		if (boolean5 == False)
            goto INSN_1837F4868
        endif

		netBuffer.Write(local153) //(Double source)

		INSN_1837F4868:

		if (boolean5 == False)
            goto INSN_1837F4AA0
        endif
		System.Single health_Value = this.Health_Value

		if (local127 > health_Value)
            goto INSN_1837F4885
        endif

		if (health_Value <= 100000)
            goto INSN_1837F4A33
        endif

		INSN_1837F4885:
		System.Object[] local159 = new System.Object[4]

		if (local159 == 0)
            goto INSN_1837F48DF
        endif

		if (local159 == 0)
            goto INSN_1837F57B0
        endif

		INSN_1837F48DF:
		local159[0] = local159
		System.Single health_Value2 = this.Health_Value

		if (local159 == 0)
            goto INSN_1837F4934
        endif

		if (local159 == 0)
            goto INSN_1837F57D6
        endif

		INSN_1837F4934:
		local159[1] = local159

		if (local163 == 0)
            goto INSN_1837F4986
        endif

		if (local163 == 0)
            goto INSN_1837F57F6
        endif

		INSN_1837F4986:
		local159[2] = local163

		if (local163 == 0)
            goto INSN_1837F49D8
        endif

		if (local163 == 0)
            goto INSN_1837F5816
        endif

		INSN_1837F49D8:
		local159[3] = local163

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local159) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1837F4A33:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1837F4A46
        endif

		if (health_Value3 <= 100000)
            goto INSN_1837F4A49
        endif

		INSN_1837F4A46:

		INSN_1837F4A49:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1837F4A5D
        endif

		if (local127 <= 100000)
            goto INSN_1837F4A60
        endif

		INSN_1837F4A5D:
		ulong local171 = 0

		INSN_1837F4A60:
		ulong local173 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local171, local173, 100000, local174) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1837F4AA0:

		if ( == 0)
            goto INSN_1837F4ADC
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1837F4ADC
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_1837F4ADC:

		if ( == 0)
            goto INSN_1837F4AF2
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_1837F4AF2:

		if ( == 0)
            goto INSN_1837F4F3C
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_1837F4F3C
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant369 <= 0xFFF)
            goto INSN_1837F4D5B
        endif
		System.Object[] local189 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local189[0] = local189
		local189[1] = local189



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_accjchjdbjk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> buffer_RefinementstationRecipesBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> buffer_SpawnedUnitsBuffer)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 19 = 19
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
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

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

		if (local8 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1837F2F6B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local42 = 40

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837F2F6B:

		    if ( == 0)
                goto INSN_1837F2FB4
            endif
		    ulong local47 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local47, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local50 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local50, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local53 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local53, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_1837F2FB4:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1837F30AA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local60 = 41

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local63 = 0

		if (int324 <= 0)
            goto INSN_1837F30AA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local67 = 41

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local63 += 1

		INSN_1837F30AA:

		if ( == 0)
            goto INSN_1837F3187
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local74 = 42

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local77 = 0

		if (int326 <= 0)
            goto INSN_1837F3187
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local81 = 42

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local77 += 1

		INSN_1837F3187:

		if ( == 0)
            goto INSN_1837F31F5
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1837F31F5
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local89 = 43

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837F31F5:

		if ( == 0)
            goto INSN_1837F321E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1837F321E
        endif
		ulong local96 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local96, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_1837F321E:

		if ( == 0)
            goto INSN_1837F3242
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_1837F3242
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1837F3242:

		if ( == 0)
            goto INSN_1837F3256
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_1837F3256:

		if ( == 0)
            goto INSN_1837F3303
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_1837F32D9
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local110 = 44

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837F32D9:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_1837F3303:

		if ( == 0)
            goto INSN_1837F342A
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_1837F337E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1837F337E:

		if (boolean15 == False)
            goto INSN_1837F33C9
        endif
		System.Int64 local135 = 2
		ulong local136 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local136, 100000, local135) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1837F33C9:

		if (boolean16 == False)
            goto INSN_1837F33DE
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1837F33DE:

		if ( == 0)
            goto INSN_1837F342A
        endif
		System.Int64 local141 = 2
		ulong local142 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local142, 100000, local141) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1837F342A:

		if ( == 0)
            goto INSN_1837F344C
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1837F344C
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_1837F344C:

		if ( == 0)
            goto INSN_1837F3460
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_1837F3460:

		if ( == 0)
            goto INSN_1837F3581
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local154 = 45

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local157 = 0

		if (int329 <= 0)
            goto INSN_1837F3581
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local161 = 45

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local167 = 0
		System.Int64 local168 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local167, local168) //(Int32 min, Int32 max)
		ulong local171 = 0
		System.Int64 local172 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local171, local172) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local171) //(T elem)
		local157 += 1

		INSN_1837F3581:

		if ( == 0)
            goto INSN_1837F35E3
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_1837F35E3
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local179 = 0

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Int32 int3216 = networkId6.Add(local179) //(T elem)

		if (int3214 != 0)
            goto INSN_1837F35B0
        endif

		INSN_1837F35E3:

		if ( == 0)
            goto INSN_1837F36B7
        endif

		System.Int32 int3217 = netBuffer.ReadInt32()
		System.Int64 local185 = 46

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local188 = 0

		if (int3217 <= 0)
            goto INSN_1837F36B7
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local192 = 46

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3218 = .Add(networkId7) //(T elem)
		local188 += 1

		INSN_1837F36B7:

		if ( == 0)
            goto INSN_1837F3798
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean22 == False)
            goto INSN_1837F370A
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1837F370A:

		if (boolean23 == False)
            goto INSN_1837F372F
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1837F372F:

		if (boolean24 == False)
            goto INSN_1837F3749
        endif
		ulong local211 = 0
		System.Int32 3 = 3

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local211, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3219

		INSN_1837F3749:

		if ( == 0)
            goto INSN_1837F378A
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant146

		INSN_1837F378A:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_1837F3798:

		if ( == 0)
            goto INSN_1837F37C9
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1837F37C9
        endif
		ulong local220 = 0
		System.Int32 31 = 31

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local220, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3220

		INSN_1837F37C9:

		if ( == 0)
            goto INSN_1837F3837
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_1837F3837
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId8
		System.Int64 local226 = 47

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837F3837:

		if ( == 0)
            goto INSN_1837F3872
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_1837F3872
        endif
		ulong local233 = 0
		System.Int64 local234 = 255

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local233, local234) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3221

		INSN_1837F3872:

		if ( == 0)
            goto INSN_1837F3907
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_1837F38A8
        endif

		System.Int32 int3222 = netBuffer.ReadInt32()
		this.UnitSpawnerstation_CurrentRecipeGuid = int3222

		INSN_1837F38A8:

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.UnitSpawnerstation_IsWorking = boolean32

		if (boolean31 == False)
            goto INSN_1837F3907
        endif
		System.Int64 local244 = 2
		ulong local245 = 0

		System.Single single7 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local245, 10000, local244) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.UnitSpawnerstation_Progress = single7

		INSN_1837F3907:
		return


