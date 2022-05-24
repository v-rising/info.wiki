Type: Snapshot_ccejifhghg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ccejifhghg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 40 = 40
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
                goto INSN_1835C4CD2
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835C4CD2:

		    if (item == 0)
                goto INSN_1835C509C
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1835C4E8B
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_1835C4D40
            endif

		    if (local37 == 0)
                goto INSN_1835C5C48
            endif

		    INSN_1835C4D40:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C4D8F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C5C68
            endif

		    INSN_1835C4D8F:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C4DDF
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835C5C88
            endif

		    INSN_1835C4DDF:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_1835C4E30
            endif

		    if (40 == 0)
                goto INSN_1835C5CA8
            endif

		    INSN_1835C4E30:
		    local37[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1835C4E8B:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1835C5063
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_1835C4F18
            endif

		    if (local48 == 0)
                goto INSN_1835C5CC8
            endif

		    INSN_1835C4F18:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_1835C4F67
            endif

		    if (local48 == 0)
                goto INSN_1835C5CE8
            endif

		    INSN_1835C4F67:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_1835C4FB4
            endif

		    if (local48 == 0)
                goto INSN_1835C5D08
            endif

		    INSN_1835C4FB4:
		    local48[2] = local48

		    if (40 == 0)
                goto INSN_1835C5005
            endif

		    if (40 == 0)
                goto INSN_1835C5D28
            endif

		    INSN_1835C5005:
		    local48[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1835C5063:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1835C509C:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1835C518F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835C518F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_1835C518F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local70 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1835C526F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local70 += 1

		System.Int32 length6 = .Length

		INSN_1835C526F:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1835C52E2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1835C52E2:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1835C531D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_1835C531D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1835C53B8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1835C53B8:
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
            goto INSN_1835C54B5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1835C54B5:
		ulong local113 = 0

		if (boolean5 == False)
            goto INSN_1835C56EE
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local113 > health_MaxRecoveryHealth)
            goto INSN_1835C54DE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1835C5681
        endif

		INSN_1835C54DE:
		System.Object[] local115 = new System.Object[4]

		if (local115 == 0)
            goto INSN_1835C5533
        endif

		if (local115 == 0)
            goto INSN_1835C5D48
        endif

		INSN_1835C5533:
		local115[0] = local115

		if (local115 == 0)
            goto INSN_1835C5586
        endif

		if (local115 == 0)
            goto INSN_1835C5D74
        endif

		INSN_1835C5586:
		local115[1] = local115

		if (local115 == 0)
            goto INSN_1835C55D6
        endif

		if (local115 == 0)
            goto INSN_1835C5D94
        endif

		INSN_1835C55D6:
		local115[2] = local115

		if (local115 == 0)
            goto INSN_1835C5626
        endif

		if (local115 == 0)
            goto INSN_1835C5DB4
        endif

		INSN_1835C5626:
		local115[3] = local115

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1835C5681:
		local117 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1835C5694
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1835C5697
        endif

		INSN_1835C5694:

		INSN_1835C5697:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1835C56AB
        endif

		if (local113 <= 100000)
            goto INSN_1835C56AE
        endif

		INSN_1835C56AB:
		ulong local124 = 0

		INSN_1835C56AE:
		ulong local126 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local124, local126, 100000, local127) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835C56EE:

		if (boolean5 == False)
            goto INSN_1835C5703
        endif

		netBuffer.Write(local124) //(Double source)

		INSN_1835C5703:

		if (boolean5 == False)
            goto INSN_1835C5930
        endif
		System.Single health_Value = this.Health_Value

		if (local113 > health_Value)
            goto INSN_1835C5720
        endif

		if (health_Value <= 100000)
            goto INSN_1835C58C3
        endif

		INSN_1835C5720:
		System.Object[] local130 = new System.Object[4]

		if (local130 == 0)
            goto INSN_1835C5775
        endif

		if (local130 == 0)
            goto INSN_1835C5DD4
        endif

		INSN_1835C5775:
		local130[0] = local130

		if (local130 == 0)
            goto INSN_1835C57C8
        endif

		if (local130 == 0)
            goto INSN_1835C5DFA
        endif

		INSN_1835C57C8:
		local130[1] = local130

		if (local130 == 0)
            goto INSN_1835C5818
        endif

		if (local130 == 0)
            goto INSN_1835C5E1A
        endif

		INSN_1835C5818:
		local130[2] = local130

		if (local130 == 0)
            goto INSN_1835C5868
        endif

		if (local130 == 0)
            goto INSN_1835C5E3A
        endif

		INSN_1835C5868:
		local130[3] = local130

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local130) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1835C58C3:
		local132 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835C58D6
        endif

		if (health_Value2 <= 100000)
            goto INSN_1835C58D9
        endif

		INSN_1835C58D6:

		INSN_1835C58D9:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835C58ED
        endif

		if (local113 <= 100000)
            goto INSN_1835C58F0
        endif

		INSN_1835C58ED:
		ulong local139 = 0

		INSN_1835C58F0:
		ulong local141 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local139, local141, 100000, local142) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835C5930:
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
            goto INSN_1835C59D8
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1835C59D8:

		if (string4 == 0)
            goto INSN_1835C59FD
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1835C59FD:

		if (string4 == 0)
            goto INSN_1835C5A1E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1835C5A1E:

		if (string4 == 0)
            goto INSN_1835C5A5A
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1835C5A5A:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1835C5ADC
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1835C5ADC:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_1835C5B25
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1835C5B25:
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		netBuffer.Write(int325) //(Boolean value)

		netBuffer.Write(int325) //(Boolean value)

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_1835C5BCC
        endif
		System.Byte wallpaper_FourSplits_ActiveIndex_0 = this.Wallpaper_FourSplits_ActiveIndex_0

		netBuffer.Write(wallpaper_FourSplits_ActiveIndex_0) //(Byte source)

		INSN_1835C5BCC:

		if (int325 == 0)
            goto INSN_1835C5BE0
        endif
		System.Byte wallpaper_FourSplits_ActiveIndex_180 = this.Wallpaper_FourSplits_ActiveIndex_180

		netBuffer.Write(wallpaper_FourSplits_ActiveIndex_180) //(Byte source)

		INSN_1835C5BE0:

		if (int325 == 0)
            goto INSN_1835C5BF4
        endif
		System.Byte wallpaper_FourSplits_ActiveIndex_270 = this.Wallpaper_FourSplits_ActiveIndex_270

		netBuffer.Write(wallpaper_FourSplits_ActiveIndex_270) //(Byte source)

		INSN_1835C5BF4:

		if (int325 == 0)
            goto INSN_1835C5C08
        endif
		System.Byte wallpaper_FourSplits_ActiveIndex_90 = this.Wallpaper_FourSplits_ActiveIndex_90

		netBuffer.Write(wallpaper_FourSplits_ActiveIndex_90) //(Byte source)

		INSN_1835C5C08:
		return
		throw new System.NullReferenceException()

		INSN_1835C5C48:

		INSN_1835C5C68:

		INSN_1835C5C88:

		INSN_1835C5CA8:

		INSN_1835C5CC8:

		INSN_1835C5CE8:

		INSN_1835C5D08:

		INSN_1835C5D28:

		INSN_1835C5D48:

		INSN_1835C5D74:

		INSN_1835C5D94:

		INSN_1835C5DB4:

		INSN_1835C5DD4:

		INSN_1835C5DFA:

		INSN_1835C5E1A:

		INSN_1835C5E3A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ccejifhghg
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
                goto INSN_1835C42BE
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835C42BE:

		    if (boolean3 == False)
                goto INSN_1835C4308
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

		    INSN_1835C4308:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1835C43FB
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1835C43FB
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1835C43FB:

		if ( == 0)
            goto INSN_1835C44D8
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_1835C44D8
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local61 += 1

		INSN_1835C44D8:

		if ( == 0)
            goto INSN_1835C4547
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1835C4547
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C4547:

		if ( == 0)
            goto INSN_1835C456C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1835C456C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1835C456C:

		if ( == 0)
            goto INSN_1835C4581
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1835C4581:

		if ( == 0)
            goto INSN_1835C462F
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_1835C4605
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C4605:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1835C462F:

		if ( == 0)
            goto INSN_1835C4757
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_1835C46AC
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1835C46AC:

		if (boolean14 == False)
            goto INSN_1835C46F7
        endif
		ulong local111 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local111, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1835C46F7:

		if (boolean15 == False)
            goto INSN_1835C470C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1835C470C:

		if (boolean16 == False)
            goto INSN_1835C4757
        endif
		ulong local116 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1835C4757:

		if ( == 0)
            goto INSN_1835C4839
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
            goto INSN_1835C47AB
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1835C47AB:

		if (boolean14 == False)
            goto INSN_1835C47D0
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1835C47D0:

		if (boolean15 == False)
            goto INSN_1835C47EA
        endif
		ulong local134 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local134, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_1835C47EA:

		if (boolean16 == False)
            goto INSN_1835C482B
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant135

		INSN_1835C482B:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_1835C4839:

		if ( == 0)
            goto INSN_1835C48AD
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835C48AD
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835C48AD:

		if ( == 0)
            goto INSN_1835C48E1
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_1835C48E1
        endif
		ulong local150 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local150, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_1835C48E1:

		if ( == 0)
            goto INSN_1835C496C
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean15 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_1835C4933
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.Wallpaper_FourSplits_ActiveIndex_0 = byte2

		INSN_1835C4933:

		if (boolean26 == False)
            goto INSN_1835C4946
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.Wallpaper_FourSplits_ActiveIndex_180 = byte3

		INSN_1835C4946:

		if (boolean15 == False)
            goto INSN_1835C4959
        endif

		System.Byte byte4 = netBuffer.ReadByte()
		this.Wallpaper_FourSplits_ActiveIndex_270 = byte4

		INSN_1835C4959:

		if (boolean28 == False)
            goto INSN_1835C496C
        endif

		System.Byte byte5 = netBuffer.ReadByte()
		this.Wallpaper_FourSplits_ActiveIndex_90 = byte5

		INSN_1835C496C:
		return


