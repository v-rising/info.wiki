Type: Snapshot_afjikicbgg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afjikicbgg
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
		System.Int32 17 = 17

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
                goto INSN_183924587
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183924587:

		    if (item == 0)
                goto INSN_183924964
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_183924747
            endif
		    System.Object[] local45 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local45 == 0)
                goto INSN_1839245F6
            endif

		    if (local45 == 0)
                goto INSN_183925E12
            endif

		    INSN_1839245F6:
		    local45[0] = local45
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183924647
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183925E32
            endif

		    INSN_183924647:
		    local45[1] = castleAreaConnection_ChunkId2
		    ulong local48 = 0

		    if (local49 == 0)
                goto INSN_183924699
            endif

		    if (local49 == 0)
                goto INSN_183925E52
            endif

		    INSN_183924699:
		    local45[2] = local49

		    if (local51 == 0)
                goto INSN_1839246EC
            endif

		    if (local51 == 0)
                goto INSN_183925E72
            endif

		    INSN_1839246EC:
		    local45[3] = local51

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_183924747:
		    ulong local56 = 0
		    ulong local57 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local57, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18392492A
            endif
		    System.Object[] local59 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local59 == 0)
                goto INSN_1839247D8
            endif

		    if (local59 == 0)
                goto INSN_183925E92
            endif

		    INSN_1839247D8:
		    local59[0] = local59
		      = this.

		    if (local59 == 0)
                goto INSN_183924829
            endif

		    if (local59 == 0)
                goto INSN_183925EB2
            endif

		    INSN_183924829:
		    local59[1] = local59

		    if (local61 == 0)
                goto INSN_183924878
            endif

		    if (local61 == 0)
                goto INSN_183925ED2
            endif

		    INSN_183924878:
		    local59[2] = local61

		    if (local63 == 0)
                goto INSN_1839248CB
            endif

		    if (local63 == 0)
                goto INSN_183925EF2
            endif

		    INSN_1839248CB:
		    local59[3] = local63

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local59) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18392492A:
		    ulong local67 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local67, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_183924964:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_183924A67
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local77 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_183924A67
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local77 += 1

		System.Int32 length3 = .Length

		INSN_183924A67:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local88 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_183924B4F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local88 += 1

		System.Int32 length6 = .Length

		INSN_183924B4F:

		if ( == 0)
            goto INSN_183924BC3
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_183924BC3
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_183924BC3:

		if ( == 0)
            goto INSN_183924C0C
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_183924C0C
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_183924C0C:

		if ( == 0)
            goto INSN_183924C49
        endif
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_183924C49
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_183924C49:

		if ( == 0)
            goto INSN_183924C5F
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_183924C5F:

		if ( == 0)
            goto INSN_183924D13
        endif
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_183924CE6
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183924CE6:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_183924D13:
		ulong local125 = 0

		if ( == 0)
            goto INSN_183925264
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
            goto INSN_183924DE3
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_183924DE3:

		if (boolean5 == False)
            goto INSN_18392501D
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local125 > health_MaxRecoveryHealth)
            goto INSN_183924E08
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_183924FB0
        endif

		INSN_183924E08:
		System.Object[] local139 = new System.Object[4]

		if (local139 == 0)
            goto INSN_183924E5C
        endif

		if (local139 == 0)
            goto INSN_183925F12
        endif

		INSN_183924E5C:
		local139[0] = local139
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local139 == 0)
            goto INSN_183924EB1
        endif

		if (local139 == 0)
            goto INSN_183925F3E
        endif

		INSN_183924EB1:
		local139[1] = local139

		if (local143 == 0)
            goto INSN_183924F03
        endif

		if (local143 == 0)
            goto INSN_183925F5E
        endif

		INSN_183924F03:
		local139[2] = local143

		if (local143 == 0)
            goto INSN_183924F55
        endif

		if (local143 == 0)
            goto INSN_183925F7E
        endif

		INSN_183924F55:
		local139[3] = local143

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local139) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_183924FB0:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183924FC3
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_183924FC6
        endif

		INSN_183924FC3:

		INSN_183924FC6:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183924FDA
        endif

		if (local125 <= 100000)
            goto INSN_183924FDD
        endif

		INSN_183924FDA:
		ulong local151 = 0

		INSN_183924FDD:
		ulong local153 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local151, local153, 100000, local154) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18392501D:

		if (boolean5 == False)
            goto INSN_183925032
        endif

		netBuffer.Write(local151) //(Double source)

		INSN_183925032:

		if (boolean5 == False)
            goto INSN_183925264
        endif
		System.Single health_Value = this.Health_Value

		if (local125 > health_Value)
            goto INSN_18392504F
        endif

		if (health_Value <= 100000)
            goto INSN_1839251F7
        endif

		INSN_18392504F:
		System.Object[] local157 = new System.Object[4]

		if (local157 == 0)
            goto INSN_1839250A3
        endif

		if (local157 == 0)
            goto INSN_183925F9E
        endif

		INSN_1839250A3:
		local157[0] = local157
		System.Single health_Value2 = this.Health_Value

		if (local157 == 0)
            goto INSN_1839250F8
        endif

		if (local157 == 0)
            goto INSN_183925FC4
        endif

		INSN_1839250F8:
		local157[1] = local157

		if (local161 == 0)
            goto INSN_18392514A
        endif

		if (local161 == 0)
            goto INSN_183925FE4
        endif

		INSN_18392514A:
		local157[2] = local161

		if (local161 == 0)
            goto INSN_18392519C
        endif

		if (local161 == 0)
            goto INSN_183926004
        endif

		INSN_18392519C:
		local157[3] = local161

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local157) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1839251F7:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18392520A
        endif

		if (health_Value3 <= 100000)
            goto INSN_18392520D
        endif

		INSN_18392520A:

		INSN_18392520D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183925221
        endif

		if (local125 <= 100000)
            goto INSN_183925224
        endif

		INSN_183925221:
		ulong local169 = 0

		INSN_183925224:
		ulong local171 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local169, local171, 100000, local172) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183925264:

		if ( == 0)
            goto INSN_1839252A0
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1839252A0
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_1839252A0:

		if ( == 0)
            goto INSN_1839252B6
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_1839252B6:

		if ( == 0)
            goto INSN_1839256F8
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_1839256F8
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant365 <= 0xFFF)
            goto INSN_183925518
        endif
		System.Object[] local187 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local187[0] = local187
		local187[1] = local187
		local187[2] = local191



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afjikicbgg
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
		System.Int32 17 = 17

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

		if (local7 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18392373F
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local40 = 255

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18392373F:

		    if ( == 0)
                goto INSN_183923788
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

		    INSN_183923788:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18392387A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local58 = 256

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_18392387A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local65 = 256

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local61 += 1

		INSN_18392387A:

		if ( == 0)
            goto INSN_183923957
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local72 = 257

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local75 = 0

		if (int326 <= 0)
            goto INSN_183923957
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local79 = 257

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local75 += 1

		INSN_183923957:

		if ( == 0)
            goto INSN_1839239C5
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1839239C5
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local87 = 258

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1839239C5:

		if ( == 0)
            goto INSN_1839239EE
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1839239EE
        endif
		ulong local94 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local94, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_1839239EE:

		if ( == 0)
            goto INSN_183923A12
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183923A12
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_183923A12:

		if ( == 0)
            goto INSN_183923A26
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_183923A26:

		if ( == 0)
            goto INSN_183923AD3
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_183923AA9
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local108 = 259

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183923AA9:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_183923AD3:

		if ( == 0)
            goto INSN_183923BFA
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_183923B4E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_183923B4E:

		if (boolean15 == False)
            goto INSN_183923B99
        endif
		System.Int64 local133 = 2
		ulong local134 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local134, 100000, local133) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_183923B99:

		if (boolean16 == False)
            goto INSN_183923BAE
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183923BAE:

		if ( == 0)
            goto INSN_183923BFA
        endif
		System.Int64 local139 = 2
		ulong local140 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local140, 100000, local139) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_183923BFA:

		if ( == 0)
            goto INSN_183923C1C
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_183923C1C
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_183923C1C:

		if ( == 0)
            goto INSN_183923C30
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_183923C30:

		if ( == 0)
            goto INSN_183923D51
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local152 = 260

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local155 = 0

		if (int329 <= 0)
            goto INSN_183923D51
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local159 = 260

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

		INSN_183923D51:

		if ( == 0)
            goto INSN_183923DB3
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_183923DB3
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local177 = 0

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Int32 int3216 = networkId6.Add(local177) //(T elem)

		if (int3214 != 0)
            goto INSN_183923D80
        endif

		INSN_183923DB3:

		if ( == 0)
            goto INSN_183923F44
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		this.Salvagestation_Active = boolean27

		if (boolean22 == False)
            goto INSN_183923E1F
        endif

		System.Int32 int3217 = netBuffer.ReadInt32()
		this.Salvagestation_CurrentItemGuid = int3217

		INSN_183923E1F:

		if (boolean23 == False)
            goto INSN_183923E7E
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Salvagestation_InputInventoryEntity = networkId7
		System.Int64 local196 = 261

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183923E7E:

		if (boolean24 == False)
            goto INSN_183923EDD
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Salvagestation_OutputInventoryEntity = networkId8
		System.Int64 local202 = 262

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183923EDD:

		if ( == 0)
            goto INSN_183923F29
        endif
		System.Int64 local206 = 2
		ulong local207 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local207, 10000, local206) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Salvagestation_Progress = single4

		INSN_183923F29:

		if ( == 0)
            goto INSN_183923F44
        endif
		ulong local211 = 0
		System.Int32 5 = 5

		System.Int32 int3218 = netBuffer.ReadRangedInteger(local211, 5) //(Int32 min, Int32 max)
		this.Salvagestation_Status = int3218

		INSN_183923F44:

		if ( == 0)
            goto INSN_183924028
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean24 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_183923F97
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single5

		INSN_183923F97:

		if (boolean29 == False)
            goto INSN_183923FBC
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		INSN_183923FBC:

		if (boolean24 == False)
            goto INSN_183923FD6
        endif
		ulong local228 = 0
		System.Int32 3 = 3

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local228, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3219

		INSN_183923FD6:

		if ( == 0)
            goto INSN_183924017
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant157

		INSN_183924017:

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean32

		INSN_183924028:

		if ( == 0)
            goto INSN_18392405C
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_18392405C
        endif
		ulong local237 = 0
		System.Int32 31 = 31

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local237, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3220

		INSN_18392405C:

		if ( == 0)
            goto INSN_1839240CD
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean34 == False)
            goto INSN_1839240CD
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId9
		System.Int64 local243 = 263

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1839240CD:

		if ( == 0)
            goto INSN_18392411B
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		if (boolean35 == False)
            goto INSN_18392411B
        endif
		ulong local250 = 0
		System.Int64 local251 = 255

		System.Int32 int3221 = netBuffer.ReadRangedInteger(local250, local251) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3221

		INSN_18392411B:
		return


