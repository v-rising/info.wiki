Type: Snapshot_acbbbkhfijc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbbbkhfijc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>& buffer_QueuedWorkstationCraftAction)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 49 = 49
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
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
                goto INSN_18369C986
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18369C986:

		    if (item == 0)
                goto INSN_18369CD64
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18369CB49
            endif
		    System.Object[] local45 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local45 == 0)
                goto INSN_18369C9F6
            endif

		    if (local45 == 0)
                goto INSN_18369E34F
            endif

		    INSN_18369C9F6:
		    local45[0] = local45
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18369CA48
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18369E36F
            endif

		    INSN_18369CA48:
		    local45[1] = castleAreaConnection_ChunkId2
		    ulong local48 = 0

		    if (local49 == 0)
                goto INSN_18369CA9A
            endif

		    if (local49 == 0)
                goto INSN_18369E38F
            endif

		    INSN_18369CA9A:
		    local45[2] = local49

		    if (local51 == 0)
                goto INSN_18369CAED
            endif

		    if (local51 == 0)
                goto INSN_18369E3AF
            endif

		    INSN_18369CAED:
		    local45[3] = local51

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18369CB49:
		    ulong local56 = 0
		    ulong local57 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local57, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18369CD2B
            endif
		    System.Object[] local59 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local59 == 0)
                goto INSN_18369CBD8
            endif

		    if (local59 == 0)
                goto INSN_18369E3CF
            endif

		    INSN_18369CBD8:
		    local59[0] = local59
		      = this.

		    if (local59 == 0)
                goto INSN_18369CC2A
            endif

		    if (local59 == 0)
                goto INSN_18369E3EF
            endif

		    INSN_18369CC2A:
		    local59[1] = local59

		    if (local61 == 0)
                goto INSN_18369CC79
            endif

		    if (local61 == 0)
                goto INSN_18369E40F
            endif

		    INSN_18369CC79:
		    local59[2] = local61

		    if (local63 == 0)
                goto INSN_18369CCCC
            endif

		    if (local63 == 0)
                goto INSN_18369E42F
            endif

		    INSN_18369CCCC:
		    local59[3] = local63

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local59) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18369CD2B:
		    ulong local67 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local67, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18369CD64:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18369CE60
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local77 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_18369CE60
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local77 += 1

		System.Int32 length3 = .Length

		INSN_18369CE60:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local88 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18369CF3C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local88 += 1

		System.Int32 length6 = .Length

		INSN_18369CF3C:

		if ( == 0)
            goto INSN_18369CFB0
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18369CFB0
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18369CFB0:

		if ( == 0)
            goto INSN_18369CFF9
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18369CFF9
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18369CFF9:

		if ( == 0)
            goto INSN_18369D037
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18369D037
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_18369D037:

		if ( == 0)
            goto INSN_18369D04E
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_18369D04E:

		if ( == 0)
            goto INSN_18369D106
        endif
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_18369D0D6
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18369D0D6:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_18369D106:
		ulong local125 = 0

		if ( == 0)
            goto INSN_18369D664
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
            goto INSN_18369D1D7
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18369D1D7:

		if (boolean5 == False)
            goto INSN_18369D417
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local125 > health_MaxRecoveryHealth)
            goto INSN_18369D1FE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18369D3A8
        endif

		INSN_18369D1FE:
		System.Object[] local139 = new System.Object[4]

		if (local139 == 0)
            goto INSN_18369D252
        endif

		if (local139 == 0)
            goto INSN_18369E44F
        endif

		INSN_18369D252:
		local139[0] = local139
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local139 == 0)
            goto INSN_18369D2A8
        endif

		if (local139 == 0)
            goto INSN_18369E47B
        endif

		INSN_18369D2A8:
		local139[1] = local139

		if (local143 == 0)
            goto INSN_18369D2FA
        endif

		if (local143 == 0)
            goto INSN_18369E49B
        endif

		INSN_18369D2FA:
		local139[2] = local143

		if (local143 == 0)
            goto INSN_18369D34C
        endif

		if (local143 == 0)
            goto INSN_18369E4BB
        endif

		INSN_18369D34C:
		local139[3] = local143

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local139) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_18369D3A8:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18369D3BC
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_18369D3C0
        endif

		INSN_18369D3BC:

		INSN_18369D3C0:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18369D3D3
        endif

		if (local125 <= 100000)
            goto INSN_18369D3D6
        endif

		INSN_18369D3D3:
		ulong local151 = 0

		INSN_18369D3D6:
		ulong local153 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local151, local153, 100000, local154) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18369D417:

		if (boolean5 == False)
            goto INSN_18369D42D
        endif

		netBuffer.Write(local151) //(Double source)

		INSN_18369D42D:

		if (boolean5 == False)
            goto INSN_18369D664
        endif
		System.Single health_Value = this.Health_Value

		if (local125 > health_Value)
            goto INSN_18369D44B
        endif

		if (health_Value <= 100000)
            goto INSN_18369D5F5
        endif

		INSN_18369D44B:
		System.Object[] local157 = new System.Object[4]

		if (local157 == 0)
            goto INSN_18369D49F
        endif

		if (local157 == 0)
            goto INSN_18369E4DB
        endif

		INSN_18369D49F:
		local157[0] = local157
		System.Single health_Value2 = this.Health_Value

		if (local157 == 0)
            goto INSN_18369D4F5
        endif

		if (local157 == 0)
            goto INSN_18369E501
        endif

		INSN_18369D4F5:
		local157[1] = local157

		if (local161 == 0)
            goto INSN_18369D547
        endif

		if (local161 == 0)
            goto INSN_18369E521
        endif

		INSN_18369D547:
		local157[2] = local161

		if (local161 == 0)
            goto INSN_18369D599
        endif

		if (local161 == 0)
            goto INSN_18369E541
        endif

		INSN_18369D599:
		local157[3] = local161

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local157) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_18369D5F5:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18369D609
        endif

		if (health_Value3 <= 100000)
            goto INSN_18369D60D
        endif

		INSN_18369D609:

		INSN_18369D60D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18369D620
        endif

		if (local125 <= 100000)
            goto INSN_18369D623
        endif

		INSN_18369D620:
		ulong local169 = 0

		INSN_18369D623:
		ulong local171 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local169, local171, 100000, local172) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18369D664:

		if ( == 0)
            goto INSN_18369D67B
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_18369D67B:

		if ( == 0)
            goto INSN_18369DAB3
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_18369DAB3
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant362 <= 0xFFF)
            goto INSN_18369D8D5
        endif
		System.Object[] local183 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local183[0] = local183
		local183[1] = local183
		local183[2] = local187
		local183[3] = local189

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local183) //(String format, Object[] args)

		INSN_18369D8D5:

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		if (boolean5 <= string5)
            goto INSN_18369DA65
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
            goto INSN_18369DA65
        endif

		INSN_18369DA65:
		ulong local207 = 0

		System.Int32 int326 = netBuffer.WriteRangedInteger(local207, 0x1000000, 0x1000000) //(Int32 min, Int32 max, Int32 value)
		local189 += 1

		System.Int32 length9 = netBuffer.Length

		INSN_18369DAB3:

		if ( == 0)
            goto INSN_18369DB27
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(length9) //(Boolean value)

		if (length9 == 0)
            goto INSN_18369DB27
        endif
		ProjectM.Network.NetworkId prisonCell_ImprisonedEntity = this.PrisonCell_ImprisonedEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, prisonCell_ImprisonedEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_18369DB27:

		if ( == 0)
            goto INSN_18369DE0E
        endif
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		netBuffer.Write(boolean7) //(Boolean value)

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_18369DBAE
        endif

		netBuffer.Write()

		INSN_18369DBAE:

		if (boolean7 == False)
            goto INSN_18369DDEE
        endif
		System.Single prisonstation_Progress = this.Prisonstation_Progress

		if (local125 > prisonstation_Progress)
            goto INSN_18369DBD5
        endif

		if (prisonstation_Progress <= 10000)
            goto INSN_18369DD7F
        endif

		INSN_18369DBD5:
		System.Object[] local225 = new System.Object[4]

		if (local225 == 0)
            goto INSN_18369DC29
        endif

		if (local225 == 0)
            goto INSN_18369E561
        endif

		INSN_18369DC29:
		local225[0] = local225
		System.Single prisonstation_Progress2 = this.Prisonstation_Progress

		if (local225 == 0)
            goto INSN_18369DC7F
        endif

		if (local225 == 0)
            goto INSN_18369E613
        endif

		INSN_18369DC7F:
		local225[1] = local225

		if (local229 == 0)
            goto INSN_18369DCD1
        endif

		if (local229 == 0)
            goto INSN_18369E633
        endif

		INSN_18369DCD1:
		local225[2] = local229

		if (local229 == 0)
            goto INSN_18369DD23
        endif

		if (local229 == 0)
            goto INSN_18369E653
        endif

		INSN_18369DD23:
		local225[3] = local229

		System.String string7 = System.String.Format("Synced Float '(float)Prisonstation_Progress' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local225) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Single prisonstation_Progress3 = this.Prisonstation_Progress

		INSN_18369DD7F:
		prisonstation_Progress2 = prisonstation_Progress3

		[instruction error - managed method being called is null]

		if (string7 != 0)
            goto INSN_18369DD93
        endif

		if (prisonstation_Progress3 <= 10000)
            goto INSN_18369DD97
        endif

		INSN_18369DD93:

		INSN_18369DD97:

		[instruction error - managed method being called is null]

		if (string7 != 0)
            goto INSN_18369DDAA
        endif

		if (local125 <= 10000)
            goto INSN_18369DDAD
        endif

		INSN_18369DDAA:

		INSN_18369DDAD:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local125, local125, 10000, local238) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18369DDEE:

		if (boolean7 == False)
            goto INSN_18369DE0E
        endif
		System.Int32 4 = 4

		System.Int32 int327 = netBuffer.WriteRangedInteger()

		INSN_18369DE0E:

		if ( == 0)
            goto INSN_18369E0BB
        endif

		System.Int32 length10 = netBuffer.Length

		netBuffer.Write(length10) //(Int32 source)
		ulong local245 = 0

		System.Int32 length11 = netBuffer.Length

		if (length11 <= 0)
            goto INSN_18369E0BB
        endif

		T item5 = netBuffer.Item
		  = .

		if (local125 > local125)
            goto INSN_18369DEBF
        endif

		INSN_18369DEBF:
		System.Object[] local248 = new System.Object[4]
		local248[0] = local248
		local248[1] = local250
		local248[2] = local252
		local248[3] = local252

		System.String string8 = System.String.Format("Synced Float '(float)element.ProgressTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local248) //(String format, Object[] args)
		ulong local256 = 0

		UnityEngine.Debug.LogError(string8) //(Object message)
		ulong local257 = 0

		System.Single single = Unity.Mathematics.math.clamp(local125, local125, 3600) //(Single x, Single a, Single b)

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single, local125, 3600, local260) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		netBuffer.Write(local256) //(Int32 source)
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.WriteRangedInteger()
		local245 += 1

		System.Int32 length12 = netBuffer.Length

		INSN_18369E0BB:

		if ( == 0)
            goto INSN_18369E1FC
        endif
		System.Int32 41 = 41

		[instruction error - managed method being called is null]
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)

		if (length12 == 0)
            goto INSN_18369E168
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18369E168:

		if (length12 == 0)
            goto INSN_18369E18F
        endif

		netBuffer.Write()
		System.Single single2 = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single2) //(Single source)

		INSN_18369E18F:

		if (length12 == 0)
            goto INSN_18369E1B0
        endif
		System.Int32 3 = 3

		System.Int32 int329 = netBuffer.WriteRangedInteger()

		INSN_18369E1B0:

		if (length12 == 0)
            goto INSN_18369E1E9
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18369E1E9:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_18369E1FC:

		if ( == 0)
            goto INSN_18369E247
        endif
		System.Int32 46 = 46

		[instruction error - managed method being called is null]

		netBuffer.Write(int329) //(Boolean value)

		if (int329 == 0)
            goto INSN_18369E247
        endif
		System.Int32 31 = 31

		System.Int32 int3210 = netBuffer.WriteRangedInteger()

		INSN_18369E247:

		if ( == 0)
            goto INSN_18369E2C1
        endif
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		int329 = int3210

		netBuffer.Write(int3210) //(Boolean value)

		if (int329 == 0)
            goto INSN_18369E2C1
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_18369E2C1:

		if ( == 0)
            goto INSN_18369E30F
        endif
		System.Int32 48 = 48

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean8) //(Boolean value)

		if (boolean8 == False)
            goto INSN_18369E30F
        endif

		System.Int32 int3211 = netBuffer.WriteRangedInteger()

		INSN_18369E30F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acbbbkhfijc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> buffer_QueuedWorkstationCraftAction)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 18 = 18
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int64 local9 = 18
		ulong local10 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local7, local10, local9) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
                goto INSN_18369BB25
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local40 = 1

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18369BB25:

		    if ( == 0)
                goto INSN_18369BB6E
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

		    INSN_18369BB6E:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18369BC6A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local58 = 2

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_18369BC6A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local65 = 2

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local61 += 1

		INSN_18369BC6A:

		if ( == 0)
            goto INSN_18369BD47
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local72 = 3

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local75 = 0

		if (int326 <= 0)
            goto INSN_18369BD47
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local79 = 3

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local75 += 1

		INSN_18369BD47:

		if ( == 0)
            goto INSN_18369BDB6
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18369BDB6
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local87 = 4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18369BDB6:

		if ( == 0)
            goto INSN_18369BDE0
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18369BDE0
        endif
		ulong local94 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local94, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_18369BDE0:

		if ( == 0)
            goto INSN_18369BE05
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18369BE05
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18369BE05:

		if ( == 0)
            goto INSN_18369BE1A
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_18369BE1A:

		if ( == 0)
            goto INSN_18369BEC8
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_18369BE9E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local108 = 5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18369BE9E:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_18369BEC8:

		if ( == 0)
            goto INSN_18369BFF6
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_18369BF4C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18369BF4C:

		if (boolean15 == False)
            goto INSN_18369BF9A
        endif
		System.Int64 local133 = 2
		ulong local135 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local135, 100000, local133) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18369BF9A:

		if (boolean16 == False)
            goto INSN_18369BFAF
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18369BFAF:

		if ( == 0)
            goto INSN_18369BFF6
        endif
		System.Int64 local139 = 2
		ulong local141 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local141, 100000, local139) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18369BFF6:

		if ( == 0)
            goto INSN_18369C00B
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_18369C00B:

		if ( == 0)
            goto INSN_18369C131
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local148 = 6

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local151 = 0

		if (int329 <= 0)
            goto INSN_18369C131
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local155 = 6

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local161 = 0
		System.Int64 local162 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local161, local162) //(Int32 min, Int32 max)
		ulong local165 = 0
		System.Int64 local166 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local165, local166) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local165) //(T elem)
		local151 += 1

		INSN_18369C131:

		if ( == 0)
            goto INSN_18369C1A0
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_18369C1A0
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.PrisonCell_ImprisonedEntity = networkId7
		System.Int64 local173 = 7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18369C1A0:

		if ( == 0)
            goto INSN_18369C24A
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_18369C1E5
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		this.Prisonstation_CurrentRecipeGuid = int3214

		INSN_18369C1E5:

		if (boolean22 == False)
            goto INSN_18369C230
        endif
		System.Int64 local185 = 2
		ulong local186 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local186, 10000, local185) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Prisonstation_Progress = single4

		INSN_18369C230:

		if (boolean23 == False)
            goto INSN_18369C24A
        endif
		ulong local190 = 0
		System.Int32 4 = 4

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local190, 4) //(Int32 min, Int32 max)
		this.Prisonstation_Status = int3215

		INSN_18369C24A:

		if ( == 0)
            goto INSN_18369C327
        endif

		System.Int32 int3216 = netBuffer.ReadInt32()

		boolean22.Clear()

		if (int3216 <= 0)
            goto INSN_18369C327
        endif
		System.Int64 local194 = 2
		ulong local196 = 0

		System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local196, 3600, local194) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		System.Int32 int3217 = netBuffer.ReadInt32()
		ulong local201 = 0
		System.Int32 3 = 3

		System.Int32 int3218 = netBuffer.ReadRangedInteger(local201, 3) //(Int32 min, Int32 max)

		System.Int32 int3219 = boolean22.Add(local201) //(T elem)

		INSN_18369C327:

		if ( == 0)
            goto INSN_18369C414
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean22 = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		boolean23 = boolean26

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_18369C383
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single6

		INSN_18369C383:

		if (boolean22 == False)
            goto INSN_18369C3A8
        endif

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single7

		System.Single single8 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single8

		INSN_18369C3A8:

		if (boolean23 == False)
            goto INSN_18369C3C2
        endif
		ulong local219 = 0
		System.Int32 3 = 3

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local219, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3220

		INSN_18369C3C2:

		if ( == 0)
            goto INSN_18369C403
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant178

		INSN_18369C403:

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean28

		INSN_18369C414:

		if ( == 0)
            goto INSN_18369C449
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_18369C449
        endif
		ulong local228 = 0
		System.Int32 31 = 31

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local228, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3221

		INSN_18369C449:

		if ( == 0)
            goto INSN_18369C4BB
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_18369C4BB
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId8
		System.Int64 local234 = 8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18369C4BB:

		if ( == 0)
            goto INSN_18369C50A
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean31 == False)
            goto INSN_18369C50A
        endif
		ulong local241 = 0
		System.Int64 local242 = 255

		System.Int32 int3222 = netBuffer.ReadRangedInteger(local241, local242) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3222

		INSN_18369C50A:
		return


