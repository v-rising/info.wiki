Type: Snapshot_hjecchefi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hjecchefi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 42 = 42
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 14) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
                goto INSN_1820B8928
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1820B8928:

		    if (item == 0)
                goto INSN_1820B8CF7
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1820B8AE1
            endif
		    System.Object[] local39 = new System.Object[4]

		    if (local39 == 0)
                goto INSN_1820B8996
            endif

		    if (local39 == 0)
                goto INSN_1820B9825
            endif

		    INSN_1820B8996:
		    local39[0] = local39
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1820B89E5
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1820B9845
            endif

		    INSN_1820B89E5:
		    local39[1] = castleAreaConnection_ChunkId2
		    ulong local42 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1820B8A35
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1820B9865
            endif

		    INSN_1820B8A35:
		    local39[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1820B8A86
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1820B9885
            endif

		    INSN_1820B8A86:
		    local39[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local39) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1820B8AE1:
		    ulong local47 = 0
		    ulong local48 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local48, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1820B8CBD
            endif
		    System.Object[] local50 = new System.Object[4]

		    if (local50 == 0)
                goto INSN_1820B8B71
            endif

		    if (local50 == 0)
                goto INSN_1820B98A5
            endif

		    INSN_1820B8B71:
		    local50[0] = local50
		      = this.

		    if (local50 == 0)
                goto INSN_1820B8BC0
            endif

		    if (local50 == 0)
                goto INSN_1820B98C5
            endif

		    INSN_1820B8BC0:
		    local50[1] = local50

		    if (local50 == 0)
                goto INSN_1820B8C0D
            endif

		    if (local50 == 0)
                goto INSN_1820B98E5
            endif

		    INSN_1820B8C0D:
		    local50[2] = local50

		    if (local50 == 0)
                goto INSN_1820B8C5E
            endif

		    if (local50 == 0)
                goto INSN_1820B9905
            endif

		    INSN_1820B8C5E:
		    local50[3] = local50

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local50) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1820B8CBD:
		    ulong local55 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local55, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1820B8CF7:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1820B8DDF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local64 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1820B8DDF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local64 += 1

		System.Int32 length3 = .Length

		INSN_1820B8DDF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local72 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1820B8EBF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local72 += 1

		System.Int32 length6 = .Length

		INSN_1820B8EBF:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1820B8F32
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1820B8F32:
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1820B8F6D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_1820B8F6D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Boolean door_OpenLeftDoor = this.Door_OpenLeftDoor

		netBuffer.Write(door_OpenLeftDoor) //(Boolean value)
		System.Boolean door_OpenState = this.Door_OpenState

		netBuffer.Write(door_OpenState) //(Boolean value)
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1820B902C
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1820B902C:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_1820B9129
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1820B9129:
		ulong local119 = 0

		if (boolean5 == False)
            goto INSN_1820B9362
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local119 > health_MaxRecoveryHealth)
            goto INSN_1820B9152
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1820B92F5
        endif

		INSN_1820B9152:
		System.Object[] local121 = new System.Object[4]

		if (local121 == 0)
            goto INSN_1820B91A7
        endif

		if (local121 == 0)
            goto INSN_1820B9925
        endif

		INSN_1820B91A7:
		local121[0] = local121

		if (local121 == 0)
            goto INSN_1820B91FA
        endif

		if (local121 == 0)
            goto INSN_1820B9951
        endif

		INSN_1820B91FA:
		local121[1] = local121

		if (local121 == 0)
            goto INSN_1820B924A
        endif

		if (local121 == 0)
            goto INSN_1820B9971
        endif

		INSN_1820B924A:
		local121[2] = local121

		if (local121 == 0)
            goto INSN_1820B929A
        endif

		if (local121 == 0)
            goto INSN_1820B9991
        endif

		INSN_1820B929A:
		local121[3] = local121

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local121) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1820B92F5:
		local123 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1820B9308
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1820B930B
        endif

		INSN_1820B9308:

		INSN_1820B930B:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1820B931F
        endif

		if (local119 <= 100000)
            goto INSN_1820B9322
        endif

		INSN_1820B931F:
		ulong local130 = 0

		INSN_1820B9322:
		ulong local132 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local130, local132, 100000, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1820B9362:

		if (boolean5 == False)
            goto INSN_1820B9377
        endif

		netBuffer.Write(local130) //(Double source)

		INSN_1820B9377:

		if (boolean5 == False)
            goto INSN_1820B95A4
        endif
		System.Single health_Value = this.Health_Value

		if (local119 > health_Value)
            goto INSN_1820B9394
        endif

		if (health_Value <= 100000)
            goto INSN_1820B9537
        endif

		INSN_1820B9394:
		System.Object[] local136 = new System.Object[4]

		if (local136 == 0)
            goto INSN_1820B93E9
        endif

		if (local136 == 0)
            goto INSN_1820B99B1
        endif

		INSN_1820B93E9:
		local136[0] = local136

		if (local136 == 0)
            goto INSN_1820B943C
        endif

		if (local136 == 0)
            goto INSN_1820B99D7
        endif

		INSN_1820B943C:
		local136[1] = local136

		if (local136 == 0)
            goto INSN_1820B948C
        endif

		if (local136 == 0)
            goto INSN_1820B99F7
        endif

		INSN_1820B948C:
		local136[2] = local136

		if (local136 == 0)
            goto INSN_1820B94DC
        endif

		if (local136 == 0)
            goto INSN_1820B9A17
        endif

		INSN_1820B94DC:
		local136[3] = local136

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local136) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1820B9537:
		local138 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1820B954A
        endif

		if (health_Value2 <= 100000)
            goto INSN_1820B954D
        endif

		INSN_1820B954A:

		INSN_1820B954D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1820B9561
        endif

		if (local119 <= 100000)
            goto INSN_1820B9564
        endif

		INSN_1820B9561:
		ulong local145 = 0

		INSN_1820B9564:
		ulong local147 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local145, local147, 100000, local148) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1820B95A4:
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1820B95DE
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_1820B95DE:
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1820B969B
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1820B969B:

		if (string4 == 0)
            goto INSN_1820B96C0
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1820B96C0:

		if (string4 == 0)
            goto INSN_1820B96E1
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1820B96E1:

		if (string4 == 0)
            goto INSN_1820B971A
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1820B971A:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1820B979C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1820B979C:
		System.Int32 41 = 41

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_1820B97E5
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1820B97E5:
		return
		throw new System.NullReferenceException()

		INSN_1820B9825:

		INSN_1820B9845:

		INSN_1820B9865:

		INSN_1820B9885:

		INSN_1820B98A5:

		INSN_1820B98C5:

		INSN_1820B98E5:

		INSN_1820B9905:

		INSN_1820B9925:

		INSN_1820B9951:

		INSN_1820B9971:

		INSN_1820B9991:

		INSN_1820B99B1:

		INSN_1820B99D7:

		INSN_1820B99F7:

		INSN_1820B9A17:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hjecchefi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 14) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1820B7F15
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local35 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820B7F15:

		    if (boolean3 == False)
                goto INSN_1820B7F5F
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

		    INSN_1820B7F5F:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1820B804B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1820B804B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1820B804B:

		if ( == 0)
            goto INSN_1820B8128
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local63 = 0

		if (int324 <= 0)
            goto INSN_1820B8128
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local63 += 1

		INSN_1820B8128:

		if ( == 0)
            goto INSN_1820B8197
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1820B8197
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820B8197:

		if ( == 0)
            goto INSN_1820B81BC
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1820B81BC
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1820B81BC:

		if ( == 0)
            goto INSN_1820B81D1
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1820B81D1:

		if ( == 0)
            goto INSN_1820B81F4
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Door_OpenLeftDoor = boolean8

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.Door_OpenState = boolean9

		INSN_1820B81F4:

		if ( == 0)
            goto INSN_1820B82A2
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean11

		if (boolean10 == False)
            goto INSN_1820B8278
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820B8278:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean14

		INSN_1820B82A2:

		if ( == 0)
            goto INSN_1820B83CA
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean19

		if (boolean15 == False)
            goto INSN_1820B831F
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1820B831F:

		if (boolean16 == False)
            goto INSN_1820B836A
        endif
		ulong local117 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local117, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1820B836A:

		if (boolean17 == False)
            goto INSN_1820B837F
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1820B837F:

		if (boolean18 == False)
            goto INSN_1820B83CA
        endif
		ulong local122 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local122, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1820B83CA:

		if ( == 0)
            goto INSN_1820B83ED
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_1820B83ED
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_1820B83ED:

		if ( == 0)
            goto INSN_1820B8402
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean21

		INSN_1820B8402:

		if ( == 0)
            goto INSN_1820B84E4
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		boolean15 = boolean22

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		boolean16 = boolean23

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		boolean17 = boolean24

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean18 = boolean25

		if (boolean15 == False)
            goto INSN_1820B8456
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1820B8456:

		if (boolean16 == False)
            goto INSN_1820B847B
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1820B847B:

		if (boolean17 == False)
            goto INSN_1820B8495
        endif
		ulong local146 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local146, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_1820B8495:

		if (boolean18 == False)
            goto INSN_1820B84D6
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant143

		INSN_1820B84D6:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_1820B84E4:

		if ( == 0)
            goto INSN_1820B8560
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1820B8560
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820B8560:

		if ( == 0)
            goto INSN_1820B85A3
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_1820B85A3
        endif
		ulong local162 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local162, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_1820B85A3:
		return


