Type: Snapshot_cbgbkckhck


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbgbkckhck
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>& buffer_RefinementstationRecipesBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>& buffer_SpawnedUnitsBuffer)
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 48 = 48
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local12 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local10 += 1
		ulong local14 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local9, local14, 18) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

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
                goto INSN_184D0F989
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D0F989:

		    if (item == 0)
                goto INSN_184D0FD67
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184D0FB4C
            endif
		    System.Object[] local46 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local46 == 0)
                goto INSN_184D0F9F9
            endif

		    if (local46 == 0)
                goto INSN_184D111A8
            endif

		    INSN_184D0F9F9:
		    local46[0] = local46
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D0FA4B
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D111C8
            endif

		    INSN_184D0FA4B:
		    local46[1] = castleAreaConnection_ChunkId2
		    ulong local49 = 0

		    if (local50 == 0)
                goto INSN_184D0FA9D
            endif

		    if (local50 == 0)
                goto INSN_184D111E8
            endif

		    INSN_184D0FA9D:
		    local46[2] = local50

		    if (local52 == 0)
                goto INSN_184D0FAF0
            endif

		    if (local52 == 0)
                goto INSN_184D11208
            endif

		    INSN_184D0FAF0:
		    local46[3] = local52

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184D0FB4C:
		    ulong local57 = 0
		    ulong local58 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local58, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184D0FD2E
            endif
		    System.Object[] local60 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local60 == 0)
                goto INSN_184D0FBDB
            endif

		    if (local60 == 0)
                goto INSN_184D11228
            endif

		    INSN_184D0FBDB:
		    local60[0] = local60
		      = this.

		    if (local60 == 0)
                goto INSN_184D0FC2D
            endif

		    if (local60 == 0)
                goto INSN_184D11248
            endif

		    INSN_184D0FC2D:
		    local60[1] = local60

		    if (local62 == 0)
                goto INSN_184D0FC7C
            endif

		    if (local62 == 0)
                goto INSN_184D11268
            endif

		    INSN_184D0FC7C:
		    local60[2] = local62

		    if (local64 == 0)
                goto INSN_184D0FCCF
            endif

		    if (local64 == 0)
                goto INSN_184D11288
            endif

		    INSN_184D0FCCF:
		    local60[3] = local64

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local60) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184D0FD2E:
		    ulong local68 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local68, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184D0FD67:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184D0FE60
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local78 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184D0FE60
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local78 += 1

		System.Int32 length3 = .Length

		INSN_184D0FE60:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local89 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184D0FF3C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local89 += 1

		System.Int32 length6 = .Length

		INSN_184D0FF3C:

		if ( == 0)
            goto INSN_184D0FFB0
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184D0FFB0
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184D0FFB0:

		if ( == 0)
            goto INSN_184D0FFF9
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184D0FFF9
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184D0FFF9:

		if ( == 0)
            goto INSN_184D10037
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184D10037
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_184D10037:

		if ( == 0)
            goto INSN_184D1004E
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184D1004E:

		if ( == 0)
            goto INSN_184D10106
        endif
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_184D100D6
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184D100D6:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184D10106:
		ulong local126 = 0

		if ( == 0)
            goto INSN_184D1066B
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
            goto INSN_184D101D7
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184D101D7:

		if (boolean5 == False)
            goto INSN_184D1041A
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local126 > health_MaxRecoveryHealth)
            goto INSN_184D101FD
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184D103AD
        endif

		INSN_184D101FD:
		System.Object[] local140 = new System.Object[4]

		if (local140 == 0)
            goto INSN_184D10257
        endif

		if (local140 == 0)
            goto INSN_184D112A8
        endif

		INSN_184D10257:
		local140[0] = local140
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local140 == 0)
            goto INSN_184D102AD
        endif

		if (local140 == 0)
            goto INSN_184D112D4
        endif

		INSN_184D102AD:
		local140[1] = local140

		if (local144 == 0)
            goto INSN_184D102FF
        endif

		if (local144 == 0)
            goto INSN_184D112F4
        endif

		INSN_184D102FF:
		local140[2] = local144

		if (local144 == 0)
            goto INSN_184D10351
        endif

		if (local144 == 0)
            goto INSN_184D11314
        endif

		INSN_184D10351:
		local140[3] = local144

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local140) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184D103AD:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184D103C0
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184D103C3
        endif

		INSN_184D103C0:

		INSN_184D103C3:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184D103D7
        endif

		if (local126 <= 100000)
            goto INSN_184D103DA
        endif

		INSN_184D103D7:
		ulong local152 = 0

		INSN_184D103DA:
		ulong local154 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local152, local154, 100000, local155) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D1041A:

		if (boolean5 == False)
            goto INSN_184D10430
        endif

		netBuffer.Write(local152) //(Double source)

		INSN_184D10430:

		if (boolean5 == False)
            goto INSN_184D1066B
        endif
		System.Single health_Value = this.Health_Value

		if (local126 > health_Value)
            goto INSN_184D1044E
        endif

		if (health_Value <= 100000)
            goto INSN_184D105FE
        endif

		INSN_184D1044E:
		System.Object[] local158 = new System.Object[4]

		if (local158 == 0)
            goto INSN_184D104A8
        endif

		if (local158 == 0)
            goto INSN_184D11334
        endif

		INSN_184D104A8:
		local158[0] = local158
		System.Single health_Value2 = this.Health_Value

		if (local158 == 0)
            goto INSN_184D104FE
        endif

		if (local158 == 0)
            goto INSN_184D1135A
        endif

		INSN_184D104FE:
		local158[1] = local158

		if (local162 == 0)
            goto INSN_184D10550
        endif

		if (local162 == 0)
            goto INSN_184D1137A
        endif

		INSN_184D10550:
		local158[2] = local162

		if (local162 == 0)
            goto INSN_184D105A2
        endif

		if (local162 == 0)
            goto INSN_184D1139A
        endif

		INSN_184D105A2:
		local158[3] = local162

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local158) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184D105FE:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D10611
        endif

		if (health_Value3 <= 100000)
            goto INSN_184D10614
        endif

		INSN_184D10611:

		INSN_184D10614:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D10628
        endif

		if (local126 <= 100000)
            goto INSN_184D1062B
        endif

		INSN_184D10628:
		ulong local170 = 0

		INSN_184D1062B:
		ulong local172 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local170, local172, 100000, local173) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D1066B:

		if ( == 0)
            goto INSN_184D10682
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184D10682:

		if ( == 0)
            goto INSN_184D10AC7
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184D10AC7
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant363 <= 0xFFF)
            goto INSN_184D108E8
        endif
		System.Object[] local184 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local184[0] = local184
		local184[1] = local184
		local184[2] = local188
		local184[3] = local190



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbgbkckhck
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer> buffer_RefinementstationRecipesBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_SpawnedUnitsBuffer> buffer_SpawnedUnitsBuffer)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 18 = 18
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
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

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

		if (local8 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184D0EB78
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local41 = 392

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D0EB78:

		    if ( == 0)
                goto INSN_184D0EBC1
            endif
		    ulong local46 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local46, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local49 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local49, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local52 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local52, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184D0EBC1:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184D0ECBA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local59 = 393

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local62 = 0

		if (int324 <= 0)
            goto INSN_184D0ECBA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local66 = 393

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local62 += 1

		INSN_184D0ECBA:

		if ( == 0)
            goto INSN_184D0ED97
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local73 = 394

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local76 = 0

		if (int326 <= 0)
            goto INSN_184D0ED97
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local80 = 394

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local76 += 1

		INSN_184D0ED97:

		if ( == 0)
            goto INSN_184D0EE05
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184D0EE05
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local88 = 395

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D0EE05:

		if ( == 0)
            goto INSN_184D0EE2E
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184D0EE2E
        endif
		ulong local95 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local95, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_184D0EE2E:

		if ( == 0)
            goto INSN_184D0EE52
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184D0EE52
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184D0EE52:

		if ( == 0)
            goto INSN_184D0EE66
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_184D0EE66:

		if ( == 0)
            goto INSN_184D0EF13
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_184D0EEE9
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local109 = 396

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D0EEE9:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_184D0EF13:

		if ( == 0)
            goto INSN_184D0F03A
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_184D0EF8E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184D0EF8E:

		if (boolean15 == False)
            goto INSN_184D0EFD9
        endif
		System.Int64 local134 = 2
		ulong local135 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local135, 100000, local134) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184D0EFD9:

		if (boolean16 == False)
            goto INSN_184D0EFEE
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184D0EFEE:

		if ( == 0)
            goto INSN_184D0F03A
        endif
		System.Int64 local140 = 2
		ulong local141 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local141, 100000, local140) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184D0F03A:

		if ( == 0)
            goto INSN_184D0F04E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_184D0F04E:

		if ( == 0)
            goto INSN_184D0F171
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local149 = 397

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local152 = 0

		if (int329 <= 0)
            goto INSN_184D0F171
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local156 = 397

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local162 = 0
		System.Int64 local163 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local162, local163) //(Int32 min, Int32 max)
		ulong local166 = 0
		System.Int64 local167 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local166, local167) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local166) //(T elem)
		local152 += 1

		INSN_184D0F171:

		if ( == 0)
            goto INSN_184D0F1D3
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_184D0F1D3
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local174 = 0

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Int32 int3216 = networkId6.Add(local174) //(T elem)

		if (int3214 != 0)
            goto INSN_184D0F1A0
        endif

		INSN_184D0F1D3:

		if ( == 0)
            goto INSN_184D0F2A7
        endif

		System.Int32 int3217 = netBuffer.ReadInt32()
		System.Int64 local180 = 398

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local183 = 0

		if (int3217 <= 0)
            goto INSN_184D0F2A7
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local187 = 398

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3218 = .Add(networkId7) //(T elem)
		local183 += 1

		INSN_184D0F2A7:

		if ( == 0)
            goto INSN_184D0F388
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_184D0F2FA
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184D0F2FA:

		if (boolean22 == False)
            goto INSN_184D0F31F
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184D0F31F:

		if (boolean23 == False)
            goto INSN_184D0F339
        endif
		ulong local206 = 0
		System.Int32 3 = 3

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local206, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3219

		INSN_184D0F339:

		if ( == 0)
            goto INSN_184D0F37A
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant143

		INSN_184D0F37A:

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean25

		INSN_184D0F388:

		if ( == 0)
            goto INSN_184D0F3B9
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_184D0F3B9
        endif
		ulong local215 = 0
		System.Int32 31 = 31

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local215, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3220

		INSN_184D0F3B9:

		if ( == 0)
            goto INSN_184D0F427
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184D0F427
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId8
		System.Int64 local221 = 399

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D0F427:

		if ( == 0)
            goto INSN_184D0F462
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184D0F462
        endif
		ulong local228 = 0
		System.Int64 local229 = 255

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local228, local229) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3221

		INSN_184D0F462:

		if ( == 0)
            goto INSN_184D0F4F7
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_184D0F498
        endif

		System.Int32 int3222 = netBuffer.ReadInt32()
		this.UnitSpawnerstation_CurrentRecipeGuid = int3222

		INSN_184D0F498:

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		this.UnitSpawnerstation_IsWorking = boolean31

		if (boolean30 == False)
            goto INSN_184D0F4F7
        endif
		System.Int64 local239 = 2
		ulong local240 = 0

		System.Single single7 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local240, 10000, local239) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.UnitSpawnerstation_Progress = single7

		INSN_184D0F4F7:
		return


