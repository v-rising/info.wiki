Type: Snapshot_chgdchcfjc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_chgdchcfjc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 34 = 34
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 10) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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

		if (item != 0)
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1842536BC
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1842536BC:

		    if (item == 0)
                goto INSN_184253A8A
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18425387E
            endif
		    System.Object[] local34 = new System.Object[4]

		    if (local34 == 0)
                goto INSN_18425372E
            endif

		    if (local34 == 0)
                goto INSN_184254472
            endif

		    INSN_18425372E:
		    local34[0] = local34
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18425377D
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184254492
            endif

		    INSN_18425377D:
		    local34[1] = castleAreaConnection_ChunkId2
		    ulong local37 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1842537CD
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1842544B2
            endif

		    INSN_1842537CD:
		    local34[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18425381E
            endif

		    if (40 == 0)
                goto INSN_1842544D2
            endif

		    INSN_18425381E:
		    local34[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18425387E:
		    ulong local42 = 0
		    ulong local43 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local43, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184253A54
            endif
		    System.Object[] local45 = new System.Object[4]

		    if (local45 == 0)
                goto INSN_184253907
            endif

		    if (local45 == 0)
                goto INSN_1842544F2
            endif

		    INSN_184253907:
		    local45[0] = local45
		      = this.

		    if (local45 == 0)
                goto INSN_184253956
            endif

		    if (local45 == 0)
                goto INSN_184254512
            endif

		    INSN_184253956:
		    local45[1] = local45

		    if (local45 == 0)
                goto INSN_1842539A3
            endif

		    if (local45 == 0)
                goto INSN_184254532
            endif

		    INSN_1842539A3:
		    local45[2] = local45

		    if (40 == 0)
                goto INSN_1842539F4
            endif

		    if (40 == 0)
                goto INSN_184254552
            endif

		    INSN_1842539F4:
		    local45[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184253A54:
		    ulong local50 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local50, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184253A8A:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184253B7F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local59 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184253B7F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local59 += 1

		System.Int32 length3 = .Length

		INSN_184253B7F:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184253BF2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184253BF2:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184253C2D
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_184253C2D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184253CC8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184253CC8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184253DC5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184253DC5:
		ulong local102 = 0

		if (boolean4 == False)
            goto INSN_184253FFE
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local102 > health_MaxRecoveryHealth)
            goto INSN_184253DEE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184253F91
        endif

		INSN_184253DEE:
		System.Object[] local104 = new System.Object[4]

		if (local104 == 0)
            goto INSN_184253E43
        endif

		if (local104 == 0)
            goto INSN_184254572
        endif

		INSN_184253E43:
		local104[0] = local104

		if (local104 == 0)
            goto INSN_184253E96
        endif

		if (local104 == 0)
            goto INSN_18425459E
        endif

		INSN_184253E96:
		local104[1] = local104

		if (local104 == 0)
            goto INSN_184253EE6
        endif

		if (local104 == 0)
            goto INSN_1842545BE
        endif

		INSN_184253EE6:
		local104[2] = local104

		if (local104 == 0)
            goto INSN_184253F36
        endif

		if (local104 == 0)
            goto INSN_1842545DE
        endif

		INSN_184253F36:
		local104[3] = local104

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local104) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184253F91:
		local106 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184253FA4
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184253FA7
        endif

		INSN_184253FA4:

		INSN_184253FA7:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184253FBB
        endif

		if (local102 <= 100000)
            goto INSN_184253FBE
        endif

		INSN_184253FBB:
		ulong local113 = 0

		INSN_184253FBE:
		ulong local115 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local113, local115, 100000, local116) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184253FFE:

		if (boolean4 == False)
            goto INSN_184254013
        endif

		netBuffer.Write(local113) //(Double source)

		INSN_184254013:

		if (boolean4 == False)
            goto INSN_184254240
        endif
		System.Single health_Value = this.Health_Value

		if (local102 > health_Value)
            goto INSN_184254030
        endif

		if (health_Value <= 100000)
            goto INSN_1842541D3
        endif

		INSN_184254030:
		System.Object[] local119 = new System.Object[4]

		if (local119 == 0)
            goto INSN_184254085
        endif

		if (local119 == 0)
            goto INSN_1842545FE
        endif

		INSN_184254085:
		local119[0] = local119

		if (local119 == 0)
            goto INSN_1842540D8
        endif

		if (local119 == 0)
            goto INSN_184254624
        endif

		INSN_1842540D8:
		local119[1] = local119

		if (local119 == 0)
            goto INSN_184254128
        endif

		if (local119 == 0)
            goto INSN_184254644
        endif

		INSN_184254128:
		local119[2] = local119

		if (local119 == 0)
            goto INSN_184254178
        endif

		if (local119 == 0)
            goto INSN_184254664
        endif

		INSN_184254178:
		local119[3] = local119

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1842541D3:
		local121 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1842541E6
        endif

		if (health_Value2 <= 100000)
            goto INSN_1842541E9
        endif

		INSN_1842541E6:

		INSN_1842541E9:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1842541FD
        endif

		if (local102 <= 100000)
            goto INSN_184254200
        endif

		INSN_1842541FD:
		ulong local128 = 0

		INSN_184254200:
		ulong local130 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local128, local130, 100000, local131) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184254240:
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1842542E8
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1842542E8:

		if (string4 == 0)
            goto INSN_18425430D
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18425430D:

		if (string4 == 0)
            goto INSN_18425432E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18425432E:

		if (string4 == 0)
            goto INSN_184254367
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184254367:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1842543E9
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1842543E9:
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184254432
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184254432:
		return
		throw new System.NullReferenceException()

		INSN_184254472:

		INSN_184254492:

		INSN_1842544B2:

		INSN_1842544D2:

		INSN_1842544F2:

		INSN_184254512:

		INSN_184254532:

		INSN_184254552:

		INSN_184254572:

		INSN_18425459E:

		INSN_1842545BE:

		INSN_1842545DE:

		INSN_1842545FE:

		INSN_184254624:

		INSN_184254644:

		INSN_184254664:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_chgdchcfjc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 10) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184252E55
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184252E55:

		    if (boolean3 == False)
                goto INSN_184252E9B
            endif
		    ulong local33 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local33, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local36 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local36, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local39 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local39, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184252E9B:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_184252F7C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184252F7C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_184252F7C:

		if ( == 0)
            goto INSN_184252FF0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184252FF0
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local59 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_184252FF0:
		ulong local60 = 0

		if ( == 0)
            goto INSN_184253018
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184253018
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184253018:

		if ( == 0)
            goto INSN_18425302D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18425302D:

		if ( == 0)
            goto INSN_1842530D8
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_1842530AE
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1842530AE:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1842530D8:

		if ( == 0)
            goto INSN_1842531F8
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_184253155
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184253155:

		if (boolean14 == False)
            goto INSN_18425319C
        endif
		ulong local96 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local96, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18425319C:

		if (boolean15 == False)
            goto INSN_1842531B1
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1842531B1:

		if (boolean16 == False)
            goto INSN_1842531F8
        endif
		ulong local100 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local100, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1842531F8:

		if ( == 0)
            goto INSN_1842532DA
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
            goto INSN_18425324C
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_18425324C:

		if (boolean14 == False)
            goto INSN_184253271
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184253271:

		if (boolean15 == False)
            goto INSN_18425328B
        endif
		ulong local117 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local117, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_18425328B:

		if (boolean16 == False)
            goto INSN_1842532CC
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant118

		INSN_1842532CC:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_1842532DA:

		if ( == 0)
            goto INSN_184253353
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184253353
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184253353:

		if ( == 0)
            goto INSN_184253396
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_184253396
        endif
		ulong local132 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local132, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_184253396:
		return


