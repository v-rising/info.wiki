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
                goto INSN_1849DC342
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1849DC342:

		    if (item == 0)
                goto INSN_1849DC710
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1849DC504
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_1849DC3B4
            endif

		    if (local37 == 0)
                goto INSN_1849DD246
            endif

		    INSN_1849DC3B4:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1849DC403
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1849DD266
            endif

		    INSN_1849DC403:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1849DC453
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1849DD286
            endif

		    INSN_1849DC453:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_1849DC4A4
            endif

		    if (40 == 0)
                goto INSN_1849DD2A6
            endif

		    INSN_1849DC4A4:
		    local37[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1849DC504:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1849DC6DA
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_1849DC58D
            endif

		    if (local48 == 0)
                goto INSN_1849DD2C6
            endif

		    INSN_1849DC58D:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_1849DC5DC
            endif

		    if (local48 == 0)
                goto INSN_1849DD2E6
            endif

		    INSN_1849DC5DC:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_1849DC629
            endif

		    if (local48 == 0)
                goto INSN_1849DD306
            endif

		    INSN_1849DC629:
		    local48[2] = local48

		    if (40 == 0)
                goto INSN_1849DC67A
            endif

		    if (40 == 0)
                goto INSN_1849DD326
            endif

		    INSN_1849DC67A:
		    local48[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1849DC6DA:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1849DC710:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1849DC7FF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1849DC7FF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_1849DC7FF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local70 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1849DC8DF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local70 += 1

		System.Int32 length6 = .Length

		INSN_1849DC8DF:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1849DC952
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1849DC952:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1849DC98D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_1849DC98D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1849DCA28
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1849DCA28:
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
            goto INSN_1849DCB25
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1849DCB25:
		ulong local113 = 0

		if (boolean5 == False)
            goto INSN_1849DCD5E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local113 > health_MaxRecoveryHealth)
            goto INSN_1849DCB4E
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1849DCCF1
        endif

		INSN_1849DCB4E:
		System.Object[] local115 = new System.Object[4]

		if (local115 == 0)
            goto INSN_1849DCBA3
        endif

		if (local115 == 0)
            goto INSN_1849DD346
        endif

		INSN_1849DCBA3:
		local115[0] = local115

		if (local115 == 0)
            goto INSN_1849DCBF6
        endif

		if (local115 == 0)
            goto INSN_1849DD372
        endif

		INSN_1849DCBF6:
		local115[1] = local115

		if (local115 == 0)
            goto INSN_1849DCC46
        endif

		if (local115 == 0)
            goto INSN_1849DD392
        endif

		INSN_1849DCC46:
		local115[2] = local115

		if (local115 == 0)
            goto INSN_1849DCC96
        endif

		if (local115 == 0)
            goto INSN_1849DD3B2
        endif

		INSN_1849DCC96:
		local115[3] = local115

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1849DCCF1:
		local117 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1849DCD04
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1849DCD07
        endif

		INSN_1849DCD04:

		INSN_1849DCD07:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1849DCD1B
        endif

		if (local113 <= 100000)
            goto INSN_1849DCD1E
        endif

		INSN_1849DCD1B:
		ulong local124 = 0

		INSN_1849DCD1E:
		ulong local126 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local124, local126, 100000, local127) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1849DCD5E:

		if (boolean5 == False)
            goto INSN_1849DCD73
        endif

		netBuffer.Write(local124) //(Double source)

		INSN_1849DCD73:

		if (boolean5 == False)
            goto INSN_1849DCFA0
        endif
		System.Single health_Value = this.Health_Value

		if (local113 > health_Value)
            goto INSN_1849DCD90
        endif

		if (health_Value <= 100000)
            goto INSN_1849DCF33
        endif

		INSN_1849DCD90:
		System.Object[] local130 = new System.Object[4]

		if (local130 == 0)
            goto INSN_1849DCDE5
        endif

		if (local130 == 0)
            goto INSN_1849DD3D2
        endif

		INSN_1849DCDE5:
		local130[0] = local130

		if (local130 == 0)
            goto INSN_1849DCE38
        endif

		if (local130 == 0)
            goto INSN_1849DD3F8
        endif

		INSN_1849DCE38:
		local130[1] = local130

		if (local130 == 0)
            goto INSN_1849DCE88
        endif

		if (local130 == 0)
            goto INSN_1849DD418
        endif

		INSN_1849DCE88:
		local130[2] = local130

		if (local130 == 0)
            goto INSN_1849DCED8
        endif

		if (local130 == 0)
            goto INSN_1849DD438
        endif

		INSN_1849DCED8:
		local130[3] = local130

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local130) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1849DCF33:
		local132 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1849DCF46
        endif

		if (health_Value2 <= 100000)
            goto INSN_1849DCF49
        endif

		INSN_1849DCF46:

		INSN_1849DCF49:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1849DCF5D
        endif

		if (local113 <= 100000)
            goto INSN_1849DCF60
        endif

		INSN_1849DCF5D:
		ulong local139 = 0

		INSN_1849DCF60:
		ulong local141 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local139, local141, 100000, local142) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1849DCFA0:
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
            goto INSN_1849DD048
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1849DD048:

		if (string4 == 0)
            goto INSN_1849DD06D
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1849DD06D:

		if (string4 == 0)
            goto INSN_1849DD08E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1849DD08E:

		if (string4 == 0)
            goto INSN_1849DD0CA
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1849DD0CA:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1849DD14C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1849DD14C:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_1849DD195
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1849DD195:
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_1849DD1F2
        endif
		System.Byte wallpaper_TwoSplits_ActiveIndex_0 = this.Wallpaper_TwoSplits_ActiveIndex_0

		netBuffer.Write(wallpaper_TwoSplits_ActiveIndex_0) //(Byte source)

		INSN_1849DD1F2:

		if (int325 == 0)
            goto INSN_1849DD206
        endif
		System.Byte wallpaper_TwoSplits_ActiveIndex_180 = this.Wallpaper_TwoSplits_ActiveIndex_180

		netBuffer.Write(wallpaper_TwoSplits_ActiveIndex_180) //(Byte source)

		INSN_1849DD206:
		return
		throw new System.NullReferenceException()

		INSN_1849DD246:

		INSN_1849DD266:

		INSN_1849DD286:

		INSN_1849DD2A6:

		INSN_1849DD2C6:

		INSN_1849DD2E6:

		INSN_1849DD306:

		INSN_1849DD326:

		INSN_1849DD346:

		INSN_1849DD372:

		INSN_1849DD392:

		INSN_1849DD3B2:

		INSN_1849DD3D2:

		INSN_1849DD3F8:

		INSN_1849DD418:

		INSN_1849DD438:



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
                goto INSN_1849DB975
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1849DB975:

		    if (boolean3 == False)
                goto INSN_1849DB9BF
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

		    INSN_1849DB9BF:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1849DBAAB
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1849DBAAB
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1849DBAAB:

		if ( == 0)
            goto INSN_1849DBB88
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_1849DBB88
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local61 += 1

		INSN_1849DBB88:

		if ( == 0)
            goto INSN_1849DBBF7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1849DBBF7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849DBBF7:

		if ( == 0)
            goto INSN_1849DBC1C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1849DBC1C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1849DBC1C:

		if ( == 0)
            goto INSN_1849DBC31
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1849DBC31:

		if ( == 0)
            goto INSN_1849DBCDF
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_1849DBCB5
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849DBCB5:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1849DBCDF:

		if ( == 0)
            goto INSN_1849DBE07
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_1849DBD5C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1849DBD5C:

		if (boolean14 == False)
            goto INSN_1849DBDA7
        endif
		ulong local111 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local111, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1849DBDA7:

		if (boolean15 == False)
            goto INSN_1849DBDBC
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1849DBDBC:

		if (boolean16 == False)
            goto INSN_1849DBE07
        endif
		ulong local116 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1849DBE07:

		if ( == 0)
            goto INSN_1849DBEE9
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
            goto INSN_1849DBE5B
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1849DBE5B:

		if (boolean14 == False)
            goto INSN_1849DBE80
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1849DBE80:

		if (boolean15 == False)
            goto INSN_1849DBE9A
        endif
		ulong local134 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local134, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_1849DBE9A:

		if (boolean16 == False)
            goto INSN_1849DBEDB
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant135

		INSN_1849DBEDB:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_1849DBEE9:

		if ( == 0)
            goto INSN_1849DBF65
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1849DBF65
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1849DBF65:

		if ( == 0)
            goto INSN_1849DBF9B
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_1849DBF9B
        endif
		ulong local150 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local150, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_1849DBF9B:

		if ( == 0)
            goto INSN_1849DBFE1
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_1849DBFCE
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.Wallpaper_TwoSplits_ActiveIndex_0 = byte2

		INSN_1849DBFCE:

		if (boolean26 == False)
            goto INSN_1849DBFE1
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.Wallpaper_TwoSplits_ActiveIndex_180 = byte3

		INSN_1849DBFE1:
		return


