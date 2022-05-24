Type: Snapshot_ciiecghfjk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ciiecghfjk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 42 = 42
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 15) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
                goto INSN_18425602A
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18425602A:

		    if (item == 0)
                goto INSN_184256408
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1842561ED
            endif
		    System.Object[] local41 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local41 == 0)
                goto INSN_18425609A
            endif

		    if (local41 == 0)
                goto INSN_18425742C
            endif

		    INSN_18425609A:
		    local41[0] = local41
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1842560EC
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18425744C
            endif

		    INSN_1842560EC:
		    local41[1] = castleAreaConnection_ChunkId2
		    ulong local44 = 0

		    if (local45 == 0)
                goto INSN_18425613E
            endif

		    if (local45 == 0)
                goto INSN_18425746C
            endif

		    INSN_18425613E:
		    local41[2] = local45

		    if (local47 == 0)
                goto INSN_184256191
            endif

		    if (local47 == 0)
                goto INSN_18425748C
            endif

		    INSN_184256191:
		    local41[3] = local47

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1842561ED:
		    ulong local52 = 0
		    ulong local53 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1842563CF
            endif
		    System.Object[] local55 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local55 == 0)
                goto INSN_18425627C
            endif

		    if (local55 == 0)
                goto INSN_1842574AC
            endif

		    INSN_18425627C:
		    local55[0] = local55
		      = this.

		    if (local55 == 0)
                goto INSN_1842562CE
            endif

		    if (local55 == 0)
                goto INSN_1842574CC
            endif

		    INSN_1842562CE:
		    local55[1] = local55

		    if (local57 == 0)
                goto INSN_18425631D
            endif

		    if (local57 == 0)
                goto INSN_1842574EC
            endif

		    INSN_18425631D:
		    local55[2] = local57

		    if (local59 == 0)
                goto INSN_184256370
            endif

		    if (local59 == 0)
                goto INSN_18425750C
            endif

		    INSN_184256370:
		    local55[3] = local59

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local55) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1842563CF:
		    ulong local63 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local63, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184256408:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184256500
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local73 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184256500
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local73 += 1

		System.Int32 length3 = .Length

		INSN_184256500:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local85 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1842565F0
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local85 += 1

		System.Int32 length6 = .Length

		INSN_1842565F0:

		if ( == 0)
            goto INSN_184256664
        endif
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184256664
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184256664:

		if ( == 0)
            goto INSN_1842566A2
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1842566A2
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_1842566A2:

		if ( == 0)
            goto INSN_1842566B9
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_1842566B9:

		if ( == 0)
            goto INSN_184256771
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184256741
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184256741:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184256771:

		if ( == 0)
            goto INSN_184256CDF
        endif
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184256847
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184256847:
		ulong local131 = 0

		if (boolean5 == False)
            goto INSN_184256A8E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local131 > health_MaxRecoveryHealth)
            goto INSN_184256871
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184256A21
        endif

		INSN_184256871:
		System.Object[] local133 = new System.Object[4]

		if (local133 == 0)
            goto INSN_1842568CB
        endif

		if (local133 == 0)
            goto INSN_18425752C
        endif

		INSN_1842568CB:
		local133[0] = local133
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local133 == 0)
            goto INSN_184256921
        endif

		if (local133 == 0)
            goto INSN_184257558
        endif

		INSN_184256921:
		local133[1] = local133

		if (local137 == 0)
            goto INSN_184256973
        endif

		if (local137 == 0)
            goto INSN_184257578
        endif

		INSN_184256973:
		local133[2] = local137

		if (local137 == 0)
            goto INSN_1842569C5
        endif

		if (local137 == 0)
            goto INSN_184257598
        endif

		INSN_1842569C5:
		local133[3] = local137

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local133) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184256A21:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184256A34
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184256A37
        endif

		INSN_184256A34:

		INSN_184256A37:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184256A4B
        endif

		if (local131 <= 100000)
            goto INSN_184256A4E
        endif

		INSN_184256A4B:
		ulong local145 = 0

		INSN_184256A4E:
		ulong local147 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local145, local147, 100000, local148) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184256A8E:

		if (boolean5 == False)
            goto INSN_184256AA4
        endif

		netBuffer.Write(local145) //(Double source)

		INSN_184256AA4:

		if (boolean5 == False)
            goto INSN_184256CDF
        endif
		System.Single health_Value = this.Health_Value

		if (local131 > health_Value)
            goto INSN_184256AC2
        endif

		if (health_Value <= 100000)
            goto INSN_184256C72
        endif

		INSN_184256AC2:
		System.Object[] local151 = new System.Object[4]

		if (local151 == 0)
            goto INSN_184256B1C
        endif

		if (local151 == 0)
            goto INSN_1842575B8
        endif

		INSN_184256B1C:
		local151[0] = local151
		System.Single health_Value2 = this.Health_Value

		if (local151 == 0)
            goto INSN_184256B72
        endif

		if (local151 == 0)
            goto INSN_1842575DE
        endif

		INSN_184256B72:
		local151[1] = local151

		if (local155 == 0)
            goto INSN_184256BC4
        endif

		if (local155 == 0)
            goto INSN_1842575FE
        endif

		INSN_184256BC4:
		local151[2] = local155

		if (local155 == 0)
            goto INSN_184256C16
        endif

		if (local155 == 0)
            goto INSN_18425761E
        endif

		INSN_184256C16:
		local151[3] = local155

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local151) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184256C72:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184256C85
        endif

		if (health_Value3 <= 100000)
            goto INSN_184256C88
        endif

		INSN_184256C85:

		INSN_184256C88:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184256C9C
        endif

		if (local131 <= 100000)
            goto INSN_184256C9F
        endif

		INSN_184256C9C:
		ulong local163 = 0

		INSN_184256C9F:
		ulong local165 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local163, local165, 100000, local166) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184256CDF:

		if ( == 0)
            goto INSN_184256D1C
        endif
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184256D1C
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184256D1C:

		if ( == 0)
            goto INSN_184256D33
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184256D33:

		if ( == 0)
            goto INSN_184257171
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184257171
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant355 <= 0xFFF)
            goto INSN_184256F98
        endif
		System.Object[] local181 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local181[0] = local181
		local181[1] = local181
		local181[2] = local185
		local181[3] = local187

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local181) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_184256F98:
		ulong local193 = 0

		System.Int32 int324 = netBuffer.WriteRangedInteger(local193, True, True) //(Int32 min, Int32 max, Int32 value)

		if (boolean5 <= True)
            goto INSN_184257120
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ciiecghfjk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local6, local8, 15) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
                goto INSN_18425542A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18425542A:

		    if ( == 0)
                goto INSN_184255473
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

		    INSN_184255473:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18425556A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local54 = 0

		if (int324 <= 0)
            goto INSN_18425556A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local54 += 1

		INSN_18425556A:

		if ( == 0)
            goto INSN_184255647
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local66 = 0

		if (int326 <= 0)
            goto INSN_184255647
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local66 += 1

		INSN_184255647:

		if ( == 0)
            goto INSN_1842556B6
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1842556B6
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1842556B6:

		if ( == 0)
            goto INSN_1842556DB
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1842556DB
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1842556DB:

		if ( == 0)
            goto INSN_1842556F0
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1842556F0:

		if ( == 0)
            goto INSN_18425579E
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184255774
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184255774:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_18425579E:

		if ( == 0)
            goto INSN_1842558C6
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_18425581A
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18425581A:

		if (boolean14 == False)
            goto INSN_184255865
        endif
		ulong local116 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184255865:

		if (boolean15 == False)
            goto INSN_18425587A
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18425587A:

		if ( == 0)
            goto INSN_1842558C6
        endif
		ulong local121 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local121, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1842558C6:

		if ( == 0)
            goto INSN_1842558E9
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_1842558E9
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_1842558E9:

		if ( == 0)
            goto INSN_1842558FE
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_1842558FE:

		if ( == 0)
            goto INSN_184255A21
        endif

		System.Int32 int328 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local135 = 0

		if (int328 <= 0)
            goto INSN_184255A21
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int329 = netBuffer.ReadInt32()
		ulong local144 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local144, 0xFFF) //(Int32 min, Int32 max)
		ulong local147 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local147, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int3212 = netBuffer.Add(local147) //(T elem)
		local135 += 1

		INSN_184255A21:

		if ( == 0)
            goto INSN_184255A6B
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_184255A6B
        endif

		Unity.Collections.FixedString64 fixedString64 = netBuffer.ReadFixedString64()
		this.NameableInteractable_Name = constant143
		  = fixedString64.
		this. = local121
		System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		this.NameableInteractable_Name.bytes.offset0016.byte0014 = byte0014
		System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		this.NameableInteractable_Name.bytes.offset0032.byte0014 = byte00142

		INSN_184255A6B:

		if ( == 0)
            goto INSN_184255B5F
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean21 == False)
            goto INSN_184255AC2
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184255AC2:

		if (boolean22 == False)
            goto INSN_184255AED
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184255AED:

		if (boolean23 == False)
            goto INSN_184255B0A
        endif
		ulong local171 = 0
		System.Int32 3 = 3

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local171, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3213

		INSN_184255B0A:

		if ( == 0)
            goto INSN_184255B4E
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant156

		INSN_184255B4E:

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean25

		INSN_184255B5F:

		if ( == 0)
            goto INSN_184255BD9
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_184255BD9
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184255BD9:

		if ( == 0)
            goto INSN_184255C28
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184255C28
        endif
		ulong local187 = 0

		System.Int32 int3214 = netBuffer.ReadRangedInteger(local187, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3214

		INSN_184255C28:
		return


