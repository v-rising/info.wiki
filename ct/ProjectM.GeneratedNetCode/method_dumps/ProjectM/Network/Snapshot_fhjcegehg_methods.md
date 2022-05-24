Type: Snapshot_fhjcegehg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fhjcegehg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>& buffer_QueuedWorkstationCraftAction)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 45 = 45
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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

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
                goto INSN_184DBE651
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184DBE651:

		    if (item == 0)
                goto INSN_184DBEA2F
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184DBE814
            endif
		    System.Object[] local44 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local44 == 0)
                goto INSN_184DBE6C1
            endif

		    if (local44 == 0)
                goto INSN_184DBFCF0
            endif

		    INSN_184DBE6C1:
		    local44[0] = local44
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184DBE713
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184DBFD10
            endif

		    INSN_184DBE713:
		    local44[1] = castleAreaConnection_ChunkId2
		    ulong local47 = 0

		    if (local48 == 0)
                goto INSN_184DBE765
            endif

		    if (local48 == 0)
                goto INSN_184DBFD30
            endif

		    INSN_184DBE765:
		    local44[2] = local48

		    if (local50 == 0)
                goto INSN_184DBE7B8
            endif

		    if (local50 == 0)
                goto INSN_184DBFD50
            endif

		    INSN_184DBE7B8:
		    local44[3] = local50

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184DBE814:
		    ulong local55 = 0
		    ulong local56 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local56, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184DBE9F6
            endif
		    System.Object[] local58 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local58 == 0)
                goto INSN_184DBE8A3
            endif

		    if (local58 == 0)
                goto INSN_184DBFD70
            endif

		    INSN_184DBE8A3:
		    local58[0] = local58
		      = this.

		    if (local58 == 0)
                goto INSN_184DBE8F5
            endif

		    if (local58 == 0)
                goto INSN_184DBFD90
            endif

		    INSN_184DBE8F5:
		    local58[1] = local58

		    if (local60 == 0)
                goto INSN_184DBE944
            endif

		    if (local60 == 0)
                goto INSN_184DBFDB0
            endif

		    INSN_184DBE944:
		    local58[2] = local60

		    if (local62 == 0)
                goto INSN_184DBE997
            endif

		    if (local62 == 0)
                goto INSN_184DBFDD0
            endif

		    INSN_184DBE997:
		    local58[3] = local62

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184DBE9F6:
		    ulong local66 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local66, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184DBEA2F:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184DBEB30
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local76 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184DBEB30
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local76 += 1

		System.Int32 length3 = .Length

		INSN_184DBEB30:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local87 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184DBEC0C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local87 += 1

		System.Int32 length6 = .Length

		INSN_184DBEC0C:

		if ( == 0)
            goto INSN_184DBEC80
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184DBEC80
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184DBEC80:

		if ( == 0)
            goto INSN_184DBECC9
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		ulong local101 = 0

		if (boolean4 == False)
            goto INSN_184DBECCB
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184DBECC9:

		INSN_184DBECCB:

		if ( == 0)
            goto INSN_184DBED09
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184DBED09
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_184DBED09:

		if ( == 0)
            goto INSN_184DBED20
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184DBED20:

		if ( == 0)
            goto INSN_184DBEDD8
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_184DBEDA8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184DBEDA8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184DBEDD8:
		ulong local125 = 0

		if ( == 0)
            goto INSN_184DBF336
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
            goto INSN_184DBEEA9
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184DBEEA9:

		if (boolean5 == False)
            goto INSN_184DBF0E9
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local125 > health_MaxRecoveryHealth)
            goto INSN_184DBEED0
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184DBF07A
        endif

		INSN_184DBEED0:
		System.Object[] local139 = new System.Object[4]

		if (local139 == 0)
            goto INSN_184DBEF24
        endif

		if (local139 == 0)
            goto INSN_184DBFDFC
        endif

		INSN_184DBEF24:
		local139[0] = local139
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local139 == 0)
            goto INSN_184DBEF7A
        endif

		if (local139 == 0)
            goto INSN_184DBFE1C
        endif

		INSN_184DBEF7A:
		local139[1] = local139

		if (local143 == 0)
            goto INSN_184DBEFCC
        endif

		if (local143 == 0)
            goto INSN_184DBFE3C
        endif

		INSN_184DBEFCC:
		local139[2] = local143

		if (local143 == 0)
            goto INSN_184DBF01E
        endif

		if (local143 == 0)
            goto INSN_184DBFE5C
        endif

		INSN_184DBF01E:
		local139[3] = local143

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local139) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184DBF07A:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184DBF08E
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184DBF092
        endif

		INSN_184DBF08E:

		INSN_184DBF092:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184DBF0A5
        endif

		if (local125 <= 100000)
            goto INSN_184DBF0A8
        endif

		INSN_184DBF0A5:
		ulong local151 = 0

		INSN_184DBF0A8:
		ulong local152 = 0
		ulong local153 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local151, local153, 100000, local154) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184DBF0E9:

		if (boolean5 == False)
            goto INSN_184DBF101
        endif

		netBuffer.Write(local151) //(Double source)

		INSN_184DBF101:

		if (boolean5 == False)
            goto INSN_184DBF336
        endif
		System.Single health_Value = this.Health_Value

		if (local125 > health_Value)
            goto INSN_184DBF11F
        endif

		if (health_Value <= 100000)
            goto INSN_184DBF2C9
        endif

		INSN_184DBF11F:
		System.Object[] local158 = new System.Object[4]

		if (local158 == 0)
            goto INSN_184DBF173
        endif

		if (local158 == 0)
            goto INSN_184DBFE82
        endif

		INSN_184DBF173:
		local158[0] = local158
		System.Single health_Value2 = this.Health_Value

		if (local158 == 0)
            goto INSN_184DBF1C9
        endif

		if (local158 == 0)
            goto INSN_184DBFEA2
        endif

		INSN_184DBF1C9:
		local158[1] = local158

		if (local162 == 0)
            goto INSN_184DBF21B
        endif

		if (local162 == 0)
            goto INSN_184DBFEC2
        endif

		INSN_184DBF21B:
		local158[2] = local162

		if (local162 == 0)
            goto INSN_184DBF26D
        endif

		if (local162 == 0)
            goto INSN_184DBFEE2
        endif

		INSN_184DBF26D:
		local158[3] = local162

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local158) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184DBF2C9:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184DBF2DD
        endif

		if (health_Value3 <= 100000)
            goto INSN_184DBF2E1
        endif

		INSN_184DBF2DD:

		INSN_184DBF2E1:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184DBF2F4
        endif

		if (local125 <= 100000)
            goto INSN_184DBF2F7
        endif

		INSN_184DBF2F4:
		ulong local170 = 0

		INSN_184DBF2F7:
		ulong local171 = 0
		ulong local172 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local170, local172, 100000, local173) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184DBF336:

		if ( == 0)
            goto INSN_184DBF373
        endif
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184DBF373
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184DBF373:

		if ( == 0)
            goto INSN_184DBF38A
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184DBF38A:

		if ( == 0)
            goto INSN_184DBF7C1
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184DBF7C1
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant363 <= 0xFFF)
            goto INSN_184DBF5E5
        endif
		System.Object[] local187 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local187[0] = local187
		local187[1] = local187
		local187[2] = local191
		local187[3] = local193



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fhjcegehg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> buffer_QueuedWorkstationCraftAction)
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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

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
                goto INSN_184DBD915
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local39 = 628

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184DBD915:

		    if ( == 0)
                goto INSN_184DBD95E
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

		    INSN_184DBD95E:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184DBDA5A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local57 = 629

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local60 = 0

		if (int324 <= 0)
            goto INSN_184DBDA5A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local64 = 629

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local60 += 1

		INSN_184DBDA5A:

		if ( == 0)
            goto INSN_184DBDB37
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local71 = 630

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local74 = 0

		if (int326 <= 0)
            goto INSN_184DBDB37
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local78 = 630

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local74 += 1

		INSN_184DBDB37:

		if ( == 0)
            goto INSN_184DBDBA6
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184DBDBA6
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local86 = 631

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184DBDBA6:

		if ( == 0)
            goto INSN_184DBDBD0
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184DBDBD0
        endif
		ulong local93 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local93, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_184DBDBD0:

		if ( == 0)
            goto INSN_184DBDBF5
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184DBDBF5
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184DBDBF5:

		if ( == 0)
            goto INSN_184DBDC0A
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_184DBDC0A:

		if ( == 0)
            goto INSN_184DBDCB8
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_184DBDC8E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local107 = 632

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184DBDC8E:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_184DBDCB8:

		if ( == 0)
            goto INSN_184DBDDE6
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_184DBDD3C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184DBDD3C:

		if (boolean15 == False)
            goto INSN_184DBDD8A
        endif
		System.Int64 local132 = 2
		ulong local134 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local134, 100000, local132) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184DBDD8A:

		if (boolean16 == False)
            goto INSN_184DBDD9F
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184DBDD9F:

		if ( == 0)
            goto INSN_184DBDDE6
        endif
		System.Int64 local138 = 2
		ulong local140 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local140, 100000, local138) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184DBDDE6:

		if ( == 0)
            goto INSN_184DBDE09
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184DBDE09
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184DBDE09:

		if ( == 0)
            goto INSN_184DBDE1D
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_184DBDE1D:

		if ( == 0)
            goto INSN_184DBDF41
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local151 = 633

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local154 = 0

		if (int329 <= 0)
            goto INSN_184DBDF41
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local158 = 633

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local164 = 0
		System.Int64 local165 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local164, local165) //(Int32 min, Int32 max)
		ulong local168 = 0
		System.Int64 local169 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local168, local169) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local168) //(T elem)
		local154 += 1

		INSN_184DBDF41:

		if ( == 0)
            goto INSN_184DBE027
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_184DBE027
        endif
		System.Int64 local174 = 2
		ulong local176 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local176, 3600, local174) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local181 = 0
		System.Int32 3 = 3

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local181, 3) //(Int32 min, Int32 max)

		System.Int32 int3217 = networkId6.Add(local181) //(T elem)

		INSN_184DBE027:

		if ( == 0)
            goto INSN_184DBE110
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_184DBE082
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single5

		INSN_184DBE082:

		if (boolean22 == False)
            goto INSN_184DBE0A7
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		INSN_184DBE0A7:

		if (boolean23 == False)
            goto INSN_184DBE0C1
        endif
		ulong local199 = 0
		System.Int32 3 = 3

		System.Int32 int3218 = netBuffer.ReadRangedInteger(local199, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3218

		INSN_184DBE0C1:

		if ( == 0)
            goto INSN_184DBE102
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant141

		INSN_184DBE102:

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean25

		INSN_184DBE110:

		if ( == 0)
            goto INSN_184DBE141
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_184DBE141
        endif
		ulong local208 = 0
		System.Int32 31 = 31

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local208, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3219

		INSN_184DBE141:

		if ( == 0)
            goto INSN_184DBE1AF
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184DBE1AF
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7
		System.Int64 local214 = 634

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184DBE1AF:

		if ( == 0)
            goto INSN_184DBE1FA
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184DBE1FA
        endif
		ulong local221 = 0
		System.Int64 local222 = 255

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local221, local222) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3220

		INSN_184DBE1FA:
		return


