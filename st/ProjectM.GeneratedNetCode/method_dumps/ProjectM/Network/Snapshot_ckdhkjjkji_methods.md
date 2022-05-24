Type: Snapshot_ckdhkjjkji


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ckdhkjjkji
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>& buffer_RefinementstationRecipesBuffer)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 50 = 50
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local11 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local9 += 1
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local8, local13, 17) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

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
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18376DBB2
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18376DBB2:

		    if (item == 0)
                goto INSN_18376DF8F
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18376DD72
            endif
		    System.Object[] local44 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local44 == 0)
                goto INSN_18376DC21
            endif

		    if (local44 == 0)
                goto INSN_18376F40E
            endif

		    INSN_18376DC21:
		    local44[0] = local44
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18376DC72
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18376F42E
            endif

		    INSN_18376DC72:
		    local44[1] = castleAreaConnection_ChunkId2
		    ulong local47 = 0

		    if (local48 == 0)
                goto INSN_18376DCC4
            endif

		    if (local48 == 0)
                goto INSN_18376F44E
            endif

		    INSN_18376DCC4:
		    local44[2] = local48

		    if (local50 == 0)
                goto INSN_18376DD17
            endif

		    if (local50 == 0)
                goto INSN_18376F46E
            endif

		    INSN_18376DD17:
		    local44[3] = local50

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18376DD72:
		    ulong local55 = 0
		    ulong local56 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local56, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18376DF55
            endif
		    System.Object[] local58 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local58 == 0)
                goto INSN_18376DE03
            endif

		    if (local58 == 0)
                goto INSN_18376F48E
            endif

		    INSN_18376DE03:
		    local58[0] = local58
		      = this.

		    if (local58 == 0)
                goto INSN_18376DE54
            endif

		    if (local58 == 0)
                goto INSN_18376F4AE
            endif

		    INSN_18376DE54:
		    local58[1] = local58

		    if (local60 == 0)
                goto INSN_18376DEA3
            endif

		    if (local60 == 0)
                goto INSN_18376F4CE
            endif

		    INSN_18376DEA3:
		    local58[2] = local60

		    if (local62 == 0)
                goto INSN_18376DEF6
            endif

		    if (local62 == 0)
                goto INSN_18376F4EE
            endif

		    INSN_18376DEF6:
		    local58[3] = local62

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18376DF55:
		    ulong local66 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local66, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18376DF8F:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18376E097
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local76 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_18376E097
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local76 += 1

		System.Int32 length3 = .Length

		INSN_18376E097:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local87 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18376E17F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local87 += 1

		System.Int32 length6 = .Length

		INSN_18376E17F:

		if ( == 0)
            goto INSN_18376E1F3
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18376E1F3
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18376E1F3:

		if ( == 0)
            goto INSN_18376E23C
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18376E23C
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18376E23C:

		if ( == 0)
            goto INSN_18376E279
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18376E279
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_18376E279:

		if ( == 0)
            goto INSN_18376E28F
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_18376E28F:

		if ( == 0)
            goto INSN_18376E343
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_18376E316
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18376E316:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_18376E343:
		ulong local124 = 0

		if ( == 0)
            goto INSN_18376E894
        endif
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18376E413
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18376E413:

		if (boolean5 == False)
            goto INSN_18376E64D
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local124 > health_MaxRecoveryHealth)
            goto INSN_18376E438
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18376E5E0
        endif

		INSN_18376E438:
		System.Object[] local138 = new System.Object[4]

		if (local138 == 0)
            goto INSN_18376E48C
        endif

		if (local138 == 0)
            goto INSN_18376F50E
        endif

		INSN_18376E48C:
		local138[0] = local138
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local138 == 0)
            goto INSN_18376E4E1
        endif

		if (local138 == 0)
            goto INSN_18376F53A
        endif

		INSN_18376E4E1:
		local138[1] = local138

		if (local142 == 0)
            goto INSN_18376E533
        endif

		if (local142 == 0)
            goto INSN_18376F55A
        endif

		INSN_18376E533:
		local138[2] = local142

		if (local142 == 0)
            goto INSN_18376E585
        endif

		if (local142 == 0)
            goto INSN_18376F57A
        endif

		INSN_18376E585:
		local138[3] = local142

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local138) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_18376E5E0:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18376E5F3
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_18376E5F6
        endif

		INSN_18376E5F3:

		INSN_18376E5F6:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18376E60A
        endif

		if (local124 <= 100000)
            goto INSN_18376E60D
        endif

		INSN_18376E60A:
		ulong local150 = 0

		INSN_18376E60D:
		ulong local152 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local150, local152, 100000, local153) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18376E64D:

		if (boolean5 == False)
            goto INSN_18376E662
        endif

		netBuffer.Write(local150) //(Double source)

		INSN_18376E662:

		if (boolean5 == False)
            goto INSN_18376E894
        endif
		System.Single health_Value = this.Health_Value

		if (local124 > health_Value)
            goto INSN_18376E67F
        endif

		if (health_Value <= 100000)
            goto INSN_18376E827
        endif

		INSN_18376E67F:
		System.Object[] local156 = new System.Object[4]

		if (local156 == 0)
            goto INSN_18376E6D3
        endif

		if (local156 == 0)
            goto INSN_18376F59A
        endif

		INSN_18376E6D3:
		local156[0] = local156
		System.Single health_Value2 = this.Health_Value

		if (local156 == 0)
            goto INSN_18376E728
        endif

		if (local156 == 0)
            goto INSN_18376F5C0
        endif

		INSN_18376E728:
		local156[1] = local156

		if (local160 == 0)
            goto INSN_18376E77A
        endif

		if (local160 == 0)
            goto INSN_18376F5E0
        endif

		INSN_18376E77A:
		local156[2] = local160

		if (local160 == 0)
            goto INSN_18376E7CC
        endif

		if (local160 == 0)
            goto INSN_18376F600
        endif

		INSN_18376E7CC:
		local156[3] = local160

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local156) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_18376E827:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18376E83A
        endif

		if (health_Value3 <= 100000)
            goto INSN_18376E83D
        endif

		INSN_18376E83A:

		INSN_18376E83D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18376E851
        endif

		if (local124 <= 100000)
            goto INSN_18376E854
        endif

		INSN_18376E851:
		ulong local168 = 0

		INSN_18376E854:
		ulong local170 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local168, local170, 100000, local171) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18376E894:

		if ( == 0)
            goto INSN_18376E8AA
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_18376E8AA:

		if ( == 0)
            goto INSN_18376ECE8
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_18376ECE8
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant359 <= 0xFFF)
            goto INSN_18376EB08
        endif
		System.Object[] local182 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local182[0] = local182
		local182[1] = local182
		local182[2] = local186
		local182[3] = local188

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local182) //(String format, Object[] args)

		INSN_18376EB08:

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		if (boolean5 <= string5)
            goto INSN_18376EC9A
        endif
		System.Object[] local196 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID4 = data.PrefabGUID
		local196[0] = local196
		local196[1] = local196
		local196[2] = local199
		local196[3] = local201

		System.String string6 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local196) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)

		if (boolean5 <= 0x1000000)
            goto INSN_18376EC9A
        endif

		INSN_18376EC9A:
		ulong local207 = 0

		System.Int32 int326 = netBuffer.WriteRangedInteger(local207, 0x1000000, 0x1000000) //(Int32 min, Int32 max, Int32 value)
		local188 += 1

		System.Int32 length9 = netBuffer.Length

		INSN_18376ECE8:

		if ( == 0)
            goto INSN_18376F0BC
        endif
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

		netBuffer.Write(length9) //(Boolean value)

		netBuffer.Write(length9) //(Boolean value)

		netBuffer.Write(length9) //(Boolean value)

		netBuffer.Write(length9) //(Boolean value)

		netBuffer.Write(length9) //(Boolean value)
		System.Boolean refinementstation_Active = this.Refinementstation_Active

		netBuffer.Write(refinementstation_Active) //(Boolean value)

		if (length9 == 0)
            goto INSN_18376EDC5
        endif

		netBuffer.Write()

		INSN_18376EDC5:

		if (length9 == 0)
            goto INSN_18376EE11
        endif
		ProjectM.Network.NetworkId refinementstation_InputInventoryEntity = this.Refinementstation_InputInventoryEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, refinementstation_InputInventoryEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_18376EE11:

		if (length9 == 0)
            goto INSN_18376EE5D
        endif
		ProjectM.Network.NetworkId refinementstation_OutputInventoryEntity = this.Refinementstation_OutputInventoryEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, refinementstation_OutputInventoryEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_18376EE5D:

		if (length9 == 0)
            goto INSN_18376F09B
        endif
		System.Single refinementstation_Progress = this.Refinementstation_Progress

		if (local124 > refinementstation_Progress)
            goto INSN_18376EE82
        endif

		if (refinementstation_Progress <= 10000)
            goto INSN_18376F02C
        endif

		INSN_18376EE82:
		System.Object[] local233 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID5 = data.PrefabGUID

		if (local233 == 0)
            goto INSN_18376EED8
        endif

		if (local233 == 0)
            goto INSN_18376F620
        endif

		INSN_18376EED8:
		local233[0] = local233
		System.Single refinementstation_Progress2 = this.Refinementstation_Progress

		if (local233 == 0)
            goto INSN_18376EF2D
        endif

		if (local233 == 0)
            goto INSN_18376F6D2
        endif

		INSN_18376EF2D:
		local233[1] = local233

		if (local237 == 0)
            goto INSN_18376EF7F
        endif

		if (local237 == 0)
            goto INSN_18376F6F2
        endif

		INSN_18376EF7F:
		local233[2] = local237

		if (local237 == 0)
            goto INSN_18376EFD1
        endif

		if (local237 == 0)
            goto INSN_18376F712
        endif

		INSN_18376EFD1:
		local233[3] = local237

		System.String string7 = System.String.Format("Synced Float '(float)Refinementstation_Progress' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local233) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Single refinementstation_Progress3 = this.Refinementstation_Progress

		INSN_18376F02C:
		refinementstation_Progress2 = refinementstation_Progress3

		[instruction error - managed method being called is null]

		if (string7 != 0)
            goto INSN_18376F03F
        endif

		if (refinementstation_Progress3 <= 10000)
            goto INSN_18376F042
        endif

		INSN_18376F03F:

		INSN_18376F042:

		[instruction error - managed method being called is null]

		if (string7 != 0)
            goto INSN_18376F056
        endif

		if (local124 <= 10000)
            goto INSN_18376F05A
        endif

		INSN_18376F056:

		INSN_18376F05A:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local124, local124, 10000, local246) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18376F09B:
		System.Int32 4 = 4

		System.Int32 int327 = netBuffer.WriteRangedInteger()

		INSN_18376F0BC:

		if ( == 0)
            goto INSN_18376F17D
        endif

		System.Int32 length10 = netBuffer.Length

		netBuffer.Write(length10) //(Int32 source)
		ulong local253 = 0

		System.Int32 length11 = netBuffer.Length

		if (length11 <= 0)
            goto INSN_18376F17D
        endif

		ProjectM.Network.Snapshot_RefinementstationRecipesBuffer item5 = netBuffer.Item
		ProjectM.PrefabGUID local257 = item5.RecipeGuid

		netBuffer.Write()

		netBuffer.Write()
		local253 += 1

		System.Int32 length12 = netBuffer.Length

		INSN_18376F17D:

		if ( == 0)
            goto INSN_18376F2BB
        endif
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		length9 = length12
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		length9 = length12

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)
		length12 = length9

		netBuffer.Write(length12) //(Boolean value)
		length12 = length9

		netBuffer.Write(length12) //(Boolean value)

		if (length12 == 0)
            goto INSN_18376F22A
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18376F22A:

		if (length12 == 0)
            goto INSN_18376F24F
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18376F24F:

		if (length9 == 0)
            goto INSN_18376F270
        endif
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.WriteRangedInteger()

		INSN_18376F270:

		if (length9 == 0)
            goto INSN_18376F2A9
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18376F2A9:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_18376F2BB:

		if ( == 0)
            goto INSN_18376F306
        endif
		System.Int32 47 = 47

		[instruction error - managed method being called is null]

		netBuffer.Write(int328) //(Boolean value)

		if (int328 == 0)
            goto INSN_18376F306
        endif
		System.Int32 31 = 31

		System.Int32 int329 = netBuffer.WriteRangedInteger()

		INSN_18376F306:

		if ( == 0)
            goto INSN_18376F380
        endif
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		int328 = int329

		netBuffer.Write(int329) //(Boolean value)

		if (int328 == 0)
            goto INSN_18376F380
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean9 = .TryAdd()

		INSN_18376F380:

		if ( == 0)
            goto INSN_18376F3CE
        endif
		System.Int32 49 = 49

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean9) //(Boolean value)

		if (boolean9 == False)
            goto INSN_18376F3CE
        endif

		System.Int32 int3210 = netBuffer.WriteRangedInteger()

		INSN_18376F3CE:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ckdhkjjkji
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> buffer_RefinementstationRecipesBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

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
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
                goto INSN_18376CD9C
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local39 = 535

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18376CD9C:

		    if ( == 0)
                goto INSN_18376CDE5
            endif
		    ulong local44 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local44, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local47 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local47, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local50 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local50, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_18376CDE5:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18376CEDA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local57 = 536

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local60 = 0

		if (int324 <= 0)
            goto INSN_18376CEDA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local64 = 536

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local60 += 1

		INSN_18376CEDA:

		if ( == 0)
            goto INSN_18376CFB7
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local71 = 537

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local74 = 0

		if (int326 <= 0)
            goto INSN_18376CFB7
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local78 = 537

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local74 += 1

		INSN_18376CFB7:

		if ( == 0)
            goto INSN_18376D025
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18376D025
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local86 = 538

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18376D025:

		if ( == 0)
            goto INSN_18376D04E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18376D04E
        endif
		ulong local93 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local93, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_18376D04E:

		if ( == 0)
            goto INSN_18376D072
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18376D072
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18376D072:

		if ( == 0)
            goto INSN_18376D086
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_18376D086:

		if ( == 0)
            goto INSN_18376D133
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_18376D109
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local107 = 539

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18376D109:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_18376D133:

		if ( == 0)
            goto INSN_18376D25A
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_18376D1AE
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18376D1AE:

		if (boolean15 == False)
            goto INSN_18376D1F9
        endif
		System.Int64 local132 = 2
		ulong local133 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local133, 100000, local132) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18376D1F9:

		if (boolean16 == False)
            goto INSN_18376D20E
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18376D20E:

		if ( == 0)
            goto INSN_18376D25A
        endif
		System.Int64 local138 = 2
		ulong local139 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local139, 100000, local138) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18376D25A:

		if ( == 0)
            goto INSN_18376D26E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_18376D26E:

		if ( == 0)
            goto INSN_18376D391
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local147 = 540

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local150 = 0

		if (int329 <= 0)
            goto INSN_18376D391
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local154 = 540

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local160 = 0
		System.Int64 local161 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local160, local161) //(Int32 min, Int32 max)
		ulong local164 = 0
		System.Int64 local165 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local164, local165) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local164) //(T elem)
		local150 += 1

		INSN_18376D391:

		if ( == 0)
            goto INSN_18376D522
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.Refinementstation_Active = boolean25

		if (boolean20 == False)
            goto INSN_18376D3FD
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		this.Refinementstation_CurrentRecipeGuid = int3214

		INSN_18376D3FD:

		if (boolean21 == False)
            goto INSN_18376D45C
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Refinementstation_InputInventoryEntity = networkId7
		System.Int64 local184 = 541

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18376D45C:

		if (boolean22 == False)
            goto INSN_18376D4BB
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Refinementstation_OutputInventoryEntity = networkId8
		System.Int64 local190 = 542

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18376D4BB:

		if ( == 0)
            goto INSN_18376D507
        endif
		System.Int64 local194 = 2
		ulong local195 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local195, 10000, local194) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Refinementstation_Progress = single4

		INSN_18376D507:

		if ( == 0)
            goto INSN_18376D522
        endif
		ulong local199 = 0
		System.Int32 4 = 4

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local199, 4) //(Int32 min, Int32 max)
		this.Refinementstation_Status = int3215

		INSN_18376D522:

		if ( == 0)
            goto INSN_18376D583
        endif

		System.Int32 int3216 = netBuffer.ReadInt32()

		networkId8.Clear()

		if (int3216 <= 0)
            goto INSN_18376D583
        endif

		System.Int32 int3217 = netBuffer.ReadInt32()
		ulong local205 = 0

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		System.Int32 int3218 = networkId8.Add(local205) //(T elem)

		if (int3216 != 0)
            goto INSN_18376D550
        endif

		INSN_18376D583:

		if ( == 0)
            goto INSN_18376D667
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean22 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_18376D5D6
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single5

		INSN_18376D5D6:

		if (boolean28 == False)
            goto INSN_18376D5FB
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		INSN_18376D5FB:

		if (boolean22 == False)
            goto INSN_18376D615
        endif
		ulong local223 = 0
		System.Int32 3 = 3

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local223, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3219

		INSN_18376D615:

		if ( == 0)
            goto INSN_18376D656
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant154

		INSN_18376D656:

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean31

		INSN_18376D667:

		if ( == 0)
            goto INSN_18376D69B
        endif

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		if (boolean32 == False)
            goto INSN_18376D69B
        endif
		ulong local232 = 0
		System.Int32 31 = 31

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local232, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3220

		INSN_18376D69B:

		if ( == 0)
            goto INSN_18376D70C
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_18376D70C
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId9
		System.Int64 local238 = 543

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18376D70C:

		if ( == 0)
            goto INSN_18376D75A
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean34 == False)
            goto INSN_18376D75A
        endif
		ulong local245 = 0
		System.Int64 local246 = 255

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local245, local246) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3221

		INSN_18376D75A:
		return


