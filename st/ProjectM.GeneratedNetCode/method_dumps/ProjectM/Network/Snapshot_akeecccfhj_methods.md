Type: Snapshot_akeecccfhj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akeecccfhj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 38 = 38
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 12) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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

		if (item != 0)
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18321F412
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18321F412:

		    if (item == 0)
                goto INSN_18321F7E0
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18321F5D4
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_18321F484
            endif

		    if (local37 == 0)
                goto INSN_183220316
            endif

		    INSN_18321F484:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18321F4D3
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183220336
            endif

		    INSN_18321F4D3:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18321F523
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183220356
            endif

		    INSN_18321F523:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18321F574
            endif

		    if (40 == 0)
                goto INSN_183220376
            endif

		    INSN_18321F574:
		    local37[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18321F5D4:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18321F7AA
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_18321F65D
            endif

		    if (local48 == 0)
                goto INSN_183220396
            endif

		    INSN_18321F65D:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_18321F6AC
            endif

		    if (local48 == 0)
                goto INSN_1832203B6
            endif

		    INSN_18321F6AC:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_18321F6F9
            endif

		    if (local48 == 0)
                goto INSN_1832203D6
            endif

		    INSN_18321F6F9:
		    local48[2] = local48

		    if (40 == 0)
                goto INSN_18321F74A
            endif

		    if (40 == 0)
                goto INSN_1832203F6
            endif

		    INSN_18321F74A:
		    local48[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18321F7AA:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18321F7E0:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18321F8CF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18321F8CF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_18321F8CF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local70 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18321F9AF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local70 += 1

		System.Int32 length6 = .Length

		INSN_18321F9AF:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18321FA22
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18321FA22:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18321FA5D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_18321FA5D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18321FAF8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18321FAF8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 25 = 25

		[instruction error - managed method being called is null]
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18321FBF5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18321FBF5:
		ulong local113 = 0

		if (boolean5 == False)
            goto INSN_18321FE2E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local113 > health_MaxRecoveryHealth)
            goto INSN_18321FC1E
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18321FDC1
        endif

		INSN_18321FC1E:
		System.Object[] local115 = new System.Object[4]

		if (local115 == 0)
            goto INSN_18321FC73
        endif

		if (local115 == 0)
            goto INSN_183220416
        endif

		INSN_18321FC73:
		local115[0] = local115

		if (local115 == 0)
            goto INSN_18321FCC6
        endif

		if (local115 == 0)
            goto INSN_183220442
        endif

		INSN_18321FCC6:
		local115[1] = local115

		if (local115 == 0)
            goto INSN_18321FD16
        endif

		if (local115 == 0)
            goto INSN_183220462
        endif

		INSN_18321FD16:
		local115[2] = local115

		if (local115 == 0)
            goto INSN_18321FD66
        endif

		if (local115 == 0)
            goto INSN_183220482
        endif

		INSN_18321FD66:
		local115[3] = local115

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18321FDC1:
		local117 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18321FDD4
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18321FDD7
        endif

		INSN_18321FDD4:

		INSN_18321FDD7:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18321FDEB
        endif

		if (local113 <= 100000)
            goto INSN_18321FDEE
        endif

		INSN_18321FDEB:
		ulong local124 = 0

		INSN_18321FDEE:
		ulong local126 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local124, local126, 100000, local127) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18321FE2E:

		if (boolean5 == False)
            goto INSN_18321FE43
        endif

		netBuffer.Write(local124) //(Double source)

		INSN_18321FE43:

		if (boolean5 == False)
            goto INSN_183220070
        endif
		System.Single health_Value = this.Health_Value

		if (local113 > health_Value)
            goto INSN_18321FE60
        endif

		if (health_Value <= 100000)
            goto INSN_183220003
        endif

		INSN_18321FE60:
		System.Object[] local130 = new System.Object[4]

		if (local130 == 0)
            goto INSN_18321FEB5
        endif

		if (local130 == 0)
            goto INSN_1832204A2
        endif

		INSN_18321FEB5:
		local130[0] = local130

		if (local130 == 0)
            goto INSN_18321FF08
        endif

		if (local130 == 0)
            goto INSN_1832204C8
        endif

		INSN_18321FF08:
		local130[1] = local130

		if (local130 == 0)
            goto INSN_18321FF58
        endif

		if (local130 == 0)
            goto INSN_1832204E8
        endif

		INSN_18321FF58:
		local130[2] = local130

		if (local130 == 0)
            goto INSN_18321FFA8
        endif

		if (local130 == 0)
            goto INSN_183220508
        endif

		INSN_18321FFA8:
		local130[3] = local130

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local130) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_183220003:
		local132 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183220016
        endif

		if (health_Value2 <= 100000)
            goto INSN_183220019
        endif

		INSN_183220016:

		INSN_183220019:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18322002D
        endif

		if (local113 <= 100000)
            goto INSN_183220030
        endif

		INSN_18322002D:
		ulong local139 = 0

		INSN_183220030:
		ulong local141 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local139, local141, 100000, local142) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183220070:
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_183220118
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_183220118:

		if (string4 == 0)
            goto INSN_18322013D
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18322013D:

		if (string4 == 0)
            goto INSN_18322015E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18322015E:

		if (string4 == 0)
            goto INSN_18322019A
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18322019A:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18322021C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18322021C:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_183220265
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_183220265:
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_1832202C2
        endif
		System.Byte wallpaper_TwoSplits_ActiveIndex_0 = this.Wallpaper_TwoSplits_ActiveIndex_0

		netBuffer.Write(wallpaper_TwoSplits_ActiveIndex_0) //(Byte source)

		INSN_1832202C2:

		if (int325 == 0)
            goto INSN_1832202D6
        endif
		System.Byte wallpaper_TwoSplits_ActiveIndex_180 = this.Wallpaper_TwoSplits_ActiveIndex_180

		netBuffer.Write(wallpaper_TwoSplits_ActiveIndex_180) //(Byte source)

		INSN_1832202D6:
		return
		throw new System.NullReferenceException()

		INSN_183220316:

		INSN_183220336:

		INSN_183220356:

		INSN_183220376:

		INSN_183220396:

		INSN_1832203B6:

		INSN_1832203D6:

		INSN_1832203F6:

		INSN_183220416:

		INSN_183220442:

		INSN_183220462:

		INSN_183220482:

		INSN_1832204A2:

		INSN_1832204C8:

		INSN_1832204E8:

		INSN_183220508:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_akeecccfhj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 12) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18321EA45
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18321EA45:

		    if (boolean3 == False)
                goto INSN_18321EA8F
            endif
		    ulong local36 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local36, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local39 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local39, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local42 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local42, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_18321EA8F:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18321EB7B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_18321EB7B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_18321EB7B:

		if ( == 0)
            goto INSN_18321EC58
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_18321EC58
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local61 += 1

		INSN_18321EC58:

		if ( == 0)
            goto INSN_18321ECC7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18321ECC7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18321ECC7:

		if ( == 0)
            goto INSN_18321ECEC
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18321ECEC
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18321ECEC:

		if ( == 0)
            goto INSN_18321ED01
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18321ED01:

		if ( == 0)
            goto INSN_18321EDAF
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_18321ED85
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18321ED85:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_18321EDAF:

		if ( == 0)
            goto INSN_18321EED7
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_18321EE2C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18321EE2C:

		if (boolean14 == False)
            goto INSN_18321EE77
        endif
		ulong local111 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local111, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18321EE77:

		if (boolean15 == False)
            goto INSN_18321EE8C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18321EE8C:

		if (boolean16 == False)
            goto INSN_18321EED7
        endif
		ulong local116 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18321EED7:

		if ( == 0)
            goto INSN_18321EFB9
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		boolean13 = boolean18

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		boolean14 = boolean19

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean15 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean16 = boolean21

		if (boolean13 == False)
            goto INSN_18321EF2B
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_18321EF2B:

		if (boolean14 == False)
            goto INSN_18321EF50
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_18321EF50:

		if (boolean15 == False)
            goto INSN_18321EF6A
        endif
		ulong local134 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local134, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_18321EF6A:

		if (boolean16 == False)
            goto INSN_18321EFAB
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant135

		INSN_18321EFAB:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_18321EFB9:

		if ( == 0)
            goto INSN_18321F035
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18321F035
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18321F035:

		if ( == 0)
            goto INSN_18321F06B
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_18321F06B
        endif
		ulong local150 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local150, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_18321F06B:

		if ( == 0)
            goto INSN_18321F0B1
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_18321F09E
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.Wallpaper_TwoSplits_ActiveIndex_0 = byte2

		INSN_18321F09E:

		if (boolean26 == False)
            goto INSN_18321F0B1
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.Wallpaper_TwoSplits_ActiveIndex_180 = byte3

		INSN_18321F0B1:
		return


