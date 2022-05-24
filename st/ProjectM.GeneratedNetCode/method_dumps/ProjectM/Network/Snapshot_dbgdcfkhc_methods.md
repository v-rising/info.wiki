Type: Snapshot_dbgdcfkhc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dbgdcfkhc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 37 = 37
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 11) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18377419F
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18377419F:

		    if (item == 0)
                goto INSN_18377456D
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_183774361
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_183774211
            endif

		    if (local35 == 0)
                goto INSN_183774FC6
            endif

		    INSN_183774211:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183774260
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183774FE6
            endif

		    INSN_183774260:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837742B0
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183775006
            endif

		    INSN_1837742B0:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_183774301
            endif

		    if (40 == 0)
                goto INSN_183775026
            endif

		    INSN_183774301:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_183774361:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_183774537
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_1837743EA
            endif

		    if (local46 == 0)
                goto INSN_183775046
            endif

		    INSN_1837743EA:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_183774439
            endif

		    if (local46 == 0)
                goto INSN_183775066
            endif

		    INSN_183774439:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_183774486
            endif

		    if (local46 == 0)
                goto INSN_183775086
            endif

		    INSN_183774486:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_1837744D7
            endif

		    if (40 == 0)
                goto INSN_1837750A6
            endif

		    INSN_1837744D7:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_183774537:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18377456D:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18377465F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18377465F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_18377465F:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1837746D2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1837746D2:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18377470D
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_18377470D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1837747A8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1837747A8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1837748A5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1837748A5:
		ulong local103 = 0

		if (boolean4 == False)
            goto INSN_183774ADE
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local103 > health_MaxRecoveryHealth)
            goto INSN_1837748CE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_183774A71
        endif

		INSN_1837748CE:
		System.Object[] local105 = new System.Object[4]

		if (local105 == 0)
            goto INSN_183774923
        endif

		if (local105 == 0)
            goto INSN_1837750C6
        endif

		INSN_183774923:
		local105[0] = local105

		if (local105 == 0)
            goto INSN_183774976
        endif

		if (local105 == 0)
            goto INSN_1837750F2
        endif

		INSN_183774976:
		local105[1] = local105

		if (local105 == 0)
            goto INSN_1837749C6
        endif

		if (local105 == 0)
            goto INSN_183775112
        endif

		INSN_1837749C6:
		local105[2] = local105

		if (local105 == 0)
            goto INSN_183774A16
        endif

		if (local105 == 0)
            goto INSN_183775132
        endif

		INSN_183774A16:
		local105[3] = local105

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local105) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_183774A71:
		local107 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183774A84
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_183774A87
        endif

		INSN_183774A84:

		INSN_183774A87:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183774A9B
        endif

		if (local103 <= 100000)
            goto INSN_183774A9E
        endif

		INSN_183774A9B:
		ulong local114 = 0

		INSN_183774A9E:
		ulong local116 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local114, local116, 100000, local117) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183774ADE:

		if (boolean4 == False)
            goto INSN_183774AF3
        endif

		netBuffer.Write(local114) //(Double source)

		INSN_183774AF3:

		if (boolean4 == False)
            goto INSN_183774D20
        endif
		System.Single health_Value = this.Health_Value

		if (local103 > health_Value)
            goto INSN_183774B10
        endif

		if (health_Value <= 100000)
            goto INSN_183774CB3
        endif

		INSN_183774B10:
		System.Object[] local120 = new System.Object[4]

		if (local120 == 0)
            goto INSN_183774B65
        endif

		if (local120 == 0)
            goto INSN_183775152
        endif

		INSN_183774B65:
		local120[0] = local120

		if (local120 == 0)
            goto INSN_183774BB8
        endif

		if (local120 == 0)
            goto INSN_183775178
        endif

		INSN_183774BB8:
		local120[1] = local120

		if (local120 == 0)
            goto INSN_183774C08
        endif

		if (local120 == 0)
            goto INSN_183775198
        endif

		INSN_183774C08:
		local120[2] = local120

		if (local120 == 0)
            goto INSN_183774C58
        endif

		if (local120 == 0)
            goto INSN_1837751B8
        endif

		INSN_183774C58:
		local120[3] = local120

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local120) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_183774CB3:
		local122 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183774CC6
        endif

		if (health_Value2 <= 100000)
            goto INSN_183774CC9
        endif

		INSN_183774CC6:

		INSN_183774CC9:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183774CDD
        endif

		if (local103 <= 100000)
            goto INSN_183774CE0
        endif

		INSN_183774CDD:
		ulong local129 = 0

		INSN_183774CE0:
		ulong local131 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local131, 100000, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183774D20:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_183774DC8
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_183774DC8:

		if (string4 == 0)
            goto INSN_183774DED
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_183774DED:

		if (string4 == 0)
            goto INSN_183774E0E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_183774E0E:

		if (string4 == 0)
            goto INSN_183774E4A
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_183774E4A:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_183774ECC
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183774ECC:
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_183774F15
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_183774F15:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_183774F72
        endif
		System.Byte wallpaper_TwoSplits_ActiveIndex_0 = this.Wallpaper_TwoSplits_ActiveIndex_0

		netBuffer.Write(wallpaper_TwoSplits_ActiveIndex_0) //(Byte source)

		INSN_183774F72:

		if (int325 == 0)
            goto INSN_183774F86
        endif
		System.Byte wallpaper_TwoSplits_ActiveIndex_180 = this.Wallpaper_TwoSplits_ActiveIndex_180

		netBuffer.Write(wallpaper_TwoSplits_ActiveIndex_180) //(Byte source)

		INSN_183774F86:
		return
		throw new System.NullReferenceException()

		INSN_183774FC6:

		INSN_183774FE6:

		INSN_183775006:

		INSN_183775026:

		INSN_183775046:

		INSN_183775066:

		INSN_183775086:

		INSN_1837750A6:

		INSN_1837750C6:

		INSN_1837750F2:

		INSN_183775112:

		INSN_183775132:

		INSN_183775152:

		INSN_183775178:

		INSN_183775198:

		INSN_1837751B8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dbgdcfkhc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 11) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1837738F1
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837738F1:

		    if (boolean3 == False)
                goto INSN_183773937
            endif
		    ulong local34 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local34, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local37 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local37, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local40 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local40, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_183773937:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_183773A1C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_183773A1C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_183773A1C:

		if ( == 0)
            goto INSN_183773A90
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183773A90
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local60 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_183773A90:
		ulong local61 = 0

		if ( == 0)
            goto INSN_183773AB8
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183773AB8
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_183773AB8:

		if ( == 0)
            goto INSN_183773ACD
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_183773ACD:

		if ( == 0)
            goto INSN_183773B78
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_183773B4E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183773B4E:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_183773B78:

		if ( == 0)
            goto INSN_183773C98
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_183773BF5
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_183773BF5:

		if (boolean14 == False)
            goto INSN_183773C3C
        endif
		ulong local97 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local97, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_183773C3C:

		if (boolean15 == False)
            goto INSN_183773C51
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183773C51:

		if (boolean16 == False)
            goto INSN_183773C98
        endif
		ulong local101 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local101, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_183773C98:

		if ( == 0)
            goto INSN_183773D7A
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
            goto INSN_183773CEC
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_183773CEC:

		if (boolean14 == False)
            goto INSN_183773D11
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_183773D11:

		if (boolean15 == False)
            goto INSN_183773D2B
        endif
		ulong local118 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local118, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_183773D2B:

		if (boolean16 == False)
            goto INSN_183773D6C
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant120

		INSN_183773D6C:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_183773D7A:

		if ( == 0)
            goto INSN_183773DF3
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_183773DF3
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183773DF3:

		if ( == 0)
            goto INSN_183773E29
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_183773E29
        endif
		ulong local133 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local133, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_183773E29:

		if ( == 0)
            goto INSN_183773E6F
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_183773E5C
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.Wallpaper_TwoSplits_ActiveIndex_0 = byte2

		INSN_183773E5C:

		if (boolean26 == False)
            goto INSN_183773E6F
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.Wallpaper_TwoSplits_ActiveIndex_180 = byte3

		INSN_183773E6F:
		return


