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
                goto INSN_184FAFDAF
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184FAFDAF:

		    if (item == 0)
                goto INSN_184FB018C
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184FAFF6F
            endif
		    System.Object[] local47 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local47 == 0)
                goto INSN_184FAFE1E
            endif

		    if (local47 == 0)
                goto INSN_184FB1624
            endif

		    INSN_184FAFE1E:
		    local47[0] = local47
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184FAFE6F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184FB1644
            endif

		    INSN_184FAFE6F:
		    local47[1] = castleAreaConnection_ChunkId2
		    ulong local50 = 0

		    if (local51 == 0)
                goto INSN_184FAFEC1
            endif

		    if (local51 == 0)
                goto INSN_184FB1664
            endif

		    INSN_184FAFEC1:
		    local47[2] = local51

		    if (local53 == 0)
                goto INSN_184FAFF14
            endif

		    if (local53 == 0)
                goto INSN_184FB1684
            endif

		    INSN_184FAFF14:
		    local47[3] = local53

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local47) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184FAFF6F:
		    ulong local58 = 0
		    ulong local59 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local59, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184FB0152
            endif
		    System.Object[] local61 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local61 == 0)
                goto INSN_184FB0000
            endif

		    if (local61 == 0)
                goto INSN_184FB16A4
            endif

		    INSN_184FB0000:
		    local61[0] = local61
		      = this.

		    if (local61 == 0)
                goto INSN_184FB0051
            endif

		    if (local61 == 0)
                goto INSN_184FB16C4
            endif

		    INSN_184FB0051:
		    local61[1] = local61

		    if (local63 == 0)
                goto INSN_184FB00A0
            endif

		    if (local63 == 0)
                goto INSN_184FB16E4
            endif

		    INSN_184FB00A0:
		    local61[2] = local63

		    if (local65 == 0)
                goto INSN_184FB00F3
            endif

		    if (local65 == 0)
                goto INSN_184FB1704
            endif

		    INSN_184FB00F3:
		    local61[3] = local65

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local61) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184FB0152:
		    ulong local69 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local69, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184FB018C:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184FB0297
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local79 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184FB0297
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local79 += 1

		System.Int32 length3 = .Length

		INSN_184FB0297:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local90 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184FB037F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local90 += 1

		System.Int32 length6 = .Length

		INSN_184FB037F:

		if ( == 0)
            goto INSN_184FB03F3
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184FB03F3
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184FB03F3:

		if ( == 0)
            goto INSN_184FB043C
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184FB043C
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184FB043C:

		if ( == 0)
            goto INSN_184FB0479
        endif
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184FB0479
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_184FB0479:

		if ( == 0)
            goto INSN_184FB048F
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184FB048F:

		if ( == 0)
            goto INSN_184FB0543
        endif
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_184FB0516
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184FB0516:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184FB0543:
		ulong local127 = 0

		if ( == 0)
            goto INSN_184FB0AA0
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
            goto INSN_184FB0613
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184FB0613:

		if (boolean5 == False)
            goto INSN_184FB0853
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local127 > health_MaxRecoveryHealth)
            goto INSN_184FB0638
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184FB07E6
        endif

		INSN_184FB0638:
		System.Object[] local141 = new System.Object[4]

		if (local141 == 0)
            goto INSN_184FB0692
        endif

		if (local141 == 0)
            goto INSN_184FB1724
        endif

		INSN_184FB0692:
		local141[0] = local141
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local141 == 0)
            goto INSN_184FB06E7
        endif

		if (local141 == 0)
            goto INSN_184FB1750
        endif

		INSN_184FB06E7:
		local141[1] = local141

		if (local145 == 0)
            goto INSN_184FB0739
        endif

		if (local145 == 0)
            goto INSN_184FB1770
        endif

		INSN_184FB0739:
		local141[2] = local145

		if (local145 == 0)
            goto INSN_184FB078B
        endif

		if (local145 == 0)
            goto INSN_184FB1790
        endif

		INSN_184FB078B:
		local141[3] = local145

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local141) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184FB07E6:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184FB07F9
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184FB07FC
        endif

		INSN_184FB07F9:

		INSN_184FB07FC:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184FB0810
        endif

		if (local127 <= 100000)
            goto INSN_184FB0813
        endif

		INSN_184FB0810:
		ulong local153 = 0

		INSN_184FB0813:
		ulong local155 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local153, local155, 100000, local156) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FB0853:

		if (boolean5 == False)
            goto INSN_184FB0868
        endif

		netBuffer.Write(local153) //(Double source)

		INSN_184FB0868:

		if (boolean5 == False)
            goto INSN_184FB0AA0
        endif
		System.Single health_Value = this.Health_Value

		if (local127 > health_Value)
            goto INSN_184FB0885
        endif

		if (health_Value <= 100000)
            goto INSN_184FB0A33
        endif

		INSN_184FB0885:
		System.Object[] local159 = new System.Object[4]

		if (local159 == 0)
            goto INSN_184FB08DF
        endif

		if (local159 == 0)
            goto INSN_184FB17B0
        endif

		INSN_184FB08DF:
		local159[0] = local159
		System.Single health_Value2 = this.Health_Value

		if (local159 == 0)
            goto INSN_184FB0934
        endif

		if (local159 == 0)
            goto INSN_184FB17D6
        endif

		INSN_184FB0934:
		local159[1] = local159

		if (local163 == 0)
            goto INSN_184FB0986
        endif

		if (local163 == 0)
            goto INSN_184FB17F6
        endif

		INSN_184FB0986:
		local159[2] = local163

		if (local163 == 0)
            goto INSN_184FB09D8
        endif

		if (local163 == 0)
            goto INSN_184FB1816
        endif

		INSN_184FB09D8:
		local159[3] = local163

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local159) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184FB0A33:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184FB0A46
        endif

		if (health_Value3 <= 100000)
            goto INSN_184FB0A49
        endif

		INSN_184FB0A46:

		INSN_184FB0A49:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184FB0A5D
        endif

		if (local127 <= 100000)
            goto INSN_184FB0A60
        endif

		INSN_184FB0A5D:
		ulong local171 = 0

		INSN_184FB0A60:
		ulong local173 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local171, local173, 100000, local174) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FB0AA0:

		if ( == 0)
            goto INSN_184FB0ADC
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184FB0ADC
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184FB0ADC:

		if ( == 0)
            goto INSN_184FB0AF2
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184FB0AF2:

		if ( == 0)
            goto INSN_184FB0F3C
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184FB0F3C
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant369 <= 0xFFF)
            goto INSN_184FB0D5B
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
                goto INSN_184FAEF6B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local42 = 40

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184FAEF6B:

		    if ( == 0)
                goto INSN_184FAEFB4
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

		    INSN_184FAEFB4:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184FAF0AA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local60 = 41

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local63 = 0

		if (int324 <= 0)
            goto INSN_184FAF0AA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local67 = 41

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local63 += 1

		INSN_184FAF0AA:

		if ( == 0)
            goto INSN_184FAF187
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local74 = 42

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local77 = 0

		if (int326 <= 0)
            goto INSN_184FAF187
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local81 = 42

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local77 += 1

		INSN_184FAF187:

		if ( == 0)
            goto INSN_184FAF1F5
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184FAF1F5
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local89 = 43

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FAF1F5:

		if ( == 0)
            goto INSN_184FAF21E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184FAF21E
        endif
		ulong local96 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local96, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_184FAF21E:

		if ( == 0)
            goto INSN_184FAF242
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184FAF242
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184FAF242:

		if ( == 0)
            goto INSN_184FAF256
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_184FAF256:

		if ( == 0)
            goto INSN_184FAF303
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_184FAF2D9
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local110 = 44

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FAF2D9:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_184FAF303:

		if ( == 0)
            goto INSN_184FAF42A
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_184FAF37E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184FAF37E:

		if (boolean15 == False)
            goto INSN_184FAF3C9
        endif
		System.Int64 local135 = 2
		ulong local136 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local136, 100000, local135) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184FAF3C9:

		if (boolean16 == False)
            goto INSN_184FAF3DE
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184FAF3DE:

		if ( == 0)
            goto INSN_184FAF42A
        endif
		System.Int64 local141 = 2
		ulong local142 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local142, 100000, local141) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184FAF42A:

		if ( == 0)
            goto INSN_184FAF44C
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184FAF44C
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184FAF44C:

		if ( == 0)
            goto INSN_184FAF460
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_184FAF460:

		if ( == 0)
            goto INSN_184FAF581
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local154 = 45

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local157 = 0

		if (int329 <= 0)
            goto INSN_184FAF581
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

		INSN_184FAF581:

		if ( == 0)
            goto INSN_184FAF5E3
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_184FAF5E3
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local179 = 0

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Int32 int3216 = networkId6.Add(local179) //(T elem)

		if (int3214 != 0)
            goto INSN_184FAF5B0
        endif

		INSN_184FAF5E3:

		if ( == 0)
            goto INSN_184FAF6B7
        endif

		System.Int32 int3217 = netBuffer.ReadInt32()
		System.Int64 local185 = 46

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local188 = 0

		if (int3217 <= 0)
            goto INSN_184FAF6B7
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local192 = 46

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3218 = .Add(networkId7) //(T elem)
		local188 += 1

		INSN_184FAF6B7:

		if ( == 0)
            goto INSN_184FAF798
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean22 == False)
            goto INSN_184FAF70A
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184FAF70A:

		if (boolean23 == False)
            goto INSN_184FAF72F
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184FAF72F:

		if (boolean24 == False)
            goto INSN_184FAF749
        endif
		ulong local211 = 0
		System.Int32 3 = 3

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local211, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3219

		INSN_184FAF749:

		if ( == 0)
            goto INSN_184FAF78A
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant146

		INSN_184FAF78A:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_184FAF798:

		if ( == 0)
            goto INSN_184FAF7C9
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184FAF7C9
        endif
		ulong local220 = 0
		System.Int32 31 = 31

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local220, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3220

		INSN_184FAF7C9:

		if ( == 0)
            goto INSN_184FAF837
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184FAF837
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId8
		System.Int64 local226 = 47

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FAF837:

		if ( == 0)
            goto INSN_184FAF872
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_184FAF872
        endif
		ulong local233 = 0
		System.Int64 local234 = 255

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local233, local234) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3221

		INSN_184FAF872:

		if ( == 0)
            goto INSN_184FAF907
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_184FAF8A8
        endif

		System.Int32 int3222 = netBuffer.ReadInt32()
		this.UnitSpawnerstation_CurrentRecipeGuid = int3222

		INSN_184FAF8A8:

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.UnitSpawnerstation_IsWorking = boolean32

		if (boolean31 == False)
            goto INSN_184FAF907
        endif
		System.Int64 local244 = 2
		ulong local245 = 0

		System.Single single7 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local245, 10000, local244) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.UnitSpawnerstation_Progress = single7

		INSN_184FAF907:
		return


