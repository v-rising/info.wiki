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
                goto INSN_182A2BFBC
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182A2BFBC:

		    if (item == 0)
                goto INSN_182A2C38A
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_182A2C17E
            endif
		    System.Object[] local34 = new System.Object[4]

		    if (local34 == 0)
                goto INSN_182A2C02E
            endif

		    if (local34 == 0)
                goto INSN_182A2CD72
            endif

		    INSN_182A2C02E:
		    local34[0] = local34
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182A2C07D
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182A2CD92
            endif

		    INSN_182A2C07D:
		    local34[1] = castleAreaConnection_ChunkId2
		    ulong local37 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182A2C0CD
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182A2CDB2
            endif

		    INSN_182A2C0CD:
		    local34[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_182A2C11E
            endif

		    if (40 == 0)
                goto INSN_182A2CDD2
            endif

		    INSN_182A2C11E:
		    local34[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_182A2C17E:
		    ulong local42 = 0
		    ulong local43 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local43, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_182A2C354
            endif
		    System.Object[] local45 = new System.Object[4]

		    if (local45 == 0)
                goto INSN_182A2C207
            endif

		    if (local45 == 0)
                goto INSN_182A2CDF2
            endif

		    INSN_182A2C207:
		    local45[0] = local45
		      = this.

		    if (local45 == 0)
                goto INSN_182A2C256
            endif

		    if (local45 == 0)
                goto INSN_182A2CE12
            endif

		    INSN_182A2C256:
		    local45[1] = local45

		    if (local45 == 0)
                goto INSN_182A2C2A3
            endif

		    if (local45 == 0)
                goto INSN_182A2CE32
            endif

		    INSN_182A2C2A3:
		    local45[2] = local45

		    if (40 == 0)
                goto INSN_182A2C2F4
            endif

		    if (40 == 0)
                goto INSN_182A2CE52
            endif

		    INSN_182A2C2F4:
		    local45[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local45) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_182A2C354:
		    ulong local50 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local50, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_182A2C38A:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_182A2C47F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local59 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182A2C47F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local59 += 1

		System.Int32 length3 = .Length

		INSN_182A2C47F:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_182A2C4F2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_182A2C4F2:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_182A2C52D
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_182A2C52D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_182A2C5C8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_182A2C5C8:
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
            goto INSN_182A2C6C5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_182A2C6C5:
		ulong local102 = 0

		if (boolean4 == False)
            goto INSN_182A2C8FE
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local102 > health_MaxRecoveryHealth)
            goto INSN_182A2C6EE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_182A2C891
        endif

		INSN_182A2C6EE:
		System.Object[] local104 = new System.Object[4]

		if (local104 == 0)
            goto INSN_182A2C743
        endif

		if (local104 == 0)
            goto INSN_182A2CE72
        endif

		INSN_182A2C743:
		local104[0] = local104

		if (local104 == 0)
            goto INSN_182A2C796
        endif

		if (local104 == 0)
            goto INSN_182A2CE9E
        endif

		INSN_182A2C796:
		local104[1] = local104

		if (local104 == 0)
            goto INSN_182A2C7E6
        endif

		if (local104 == 0)
            goto INSN_182A2CEBE
        endif

		INSN_182A2C7E6:
		local104[2] = local104

		if (local104 == 0)
            goto INSN_182A2C836
        endif

		if (local104 == 0)
            goto INSN_182A2CEDE
        endif

		INSN_182A2C836:
		local104[3] = local104

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local104) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_182A2C891:
		local106 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182A2C8A4
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_182A2C8A7
        endif

		INSN_182A2C8A4:

		INSN_182A2C8A7:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182A2C8BB
        endif

		if (local102 <= 100000)
            goto INSN_182A2C8BE
        endif

		INSN_182A2C8BB:
		ulong local113 = 0

		INSN_182A2C8BE:
		ulong local115 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local113, local115, 100000, local116) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182A2C8FE:

		if (boolean4 == False)
            goto INSN_182A2C913
        endif

		netBuffer.Write(local113) //(Double source)

		INSN_182A2C913:

		if (boolean4 == False)
            goto INSN_182A2CB40
        endif
		System.Single health_Value = this.Health_Value

		if (local102 > health_Value)
            goto INSN_182A2C930
        endif

		if (health_Value <= 100000)
            goto INSN_182A2CAD3
        endif

		INSN_182A2C930:
		System.Object[] local119 = new System.Object[4]

		if (local119 == 0)
            goto INSN_182A2C985
        endif

		if (local119 == 0)
            goto INSN_182A2CEFE
        endif

		INSN_182A2C985:
		local119[0] = local119

		if (local119 == 0)
            goto INSN_182A2C9D8
        endif

		if (local119 == 0)
            goto INSN_182A2CF24
        endif

		INSN_182A2C9D8:
		local119[1] = local119

		if (local119 == 0)
            goto INSN_182A2CA28
        endif

		if (local119 == 0)
            goto INSN_182A2CF44
        endif

		INSN_182A2CA28:
		local119[2] = local119

		if (local119 == 0)
            goto INSN_182A2CA78
        endif

		if (local119 == 0)
            goto INSN_182A2CF64
        endif

		INSN_182A2CA78:
		local119[3] = local119

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_182A2CAD3:
		local121 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182A2CAE6
        endif

		if (health_Value2 <= 100000)
            goto INSN_182A2CAE9
        endif

		INSN_182A2CAE6:

		INSN_182A2CAE9:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182A2CAFD
        endif

		if (local102 <= 100000)
            goto INSN_182A2CB00
        endif

		INSN_182A2CAFD:
		ulong local128 = 0

		INSN_182A2CB00:
		ulong local130 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local128, local130, 100000, local131) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182A2CB40:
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
            goto INSN_182A2CBE8
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_182A2CBE8:

		if (string4 == 0)
            goto INSN_182A2CC0D
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_182A2CC0D:

		if (string4 == 0)
            goto INSN_182A2CC2E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_182A2CC2E:

		if (string4 == 0)
            goto INSN_182A2CC67
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_182A2CC67:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_182A2CCE9
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_182A2CCE9:
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_182A2CD32
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_182A2CD32:
		return
		throw new System.NullReferenceException()

		INSN_182A2CD72:

		INSN_182A2CD92:

		INSN_182A2CDB2:

		INSN_182A2CDD2:

		INSN_182A2CDF2:

		INSN_182A2CE12:

		INSN_182A2CE32:

		INSN_182A2CE52:

		INSN_182A2CE72:

		INSN_182A2CE9E:

		INSN_182A2CEBE:

		INSN_182A2CEDE:

		INSN_182A2CEFE:

		INSN_182A2CF24:

		INSN_182A2CF44:

		INSN_182A2CF64:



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
                goto INSN_182A2B755
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local30 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182A2B755:

		    if (boolean3 == False)
                goto INSN_182A2B79B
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

		    INSN_182A2B79B:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_182A2B87C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_182A2B87C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_182A2B87C:

		if ( == 0)
            goto INSN_182A2B8F0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182A2B8F0
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local59 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_182A2B8F0:
		ulong local60 = 0

		if ( == 0)
            goto INSN_182A2B918
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182A2B918
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_182A2B918:

		if ( == 0)
            goto INSN_182A2B92D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_182A2B92D:

		if ( == 0)
            goto INSN_182A2B9D8
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_182A2B9AE
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A2B9AE:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_182A2B9D8:

		if ( == 0)
            goto INSN_182A2BAF8
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_182A2BA55
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_182A2BA55:

		if (boolean14 == False)
            goto INSN_182A2BA9C
        endif
		ulong local96 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local96, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_182A2BA9C:

		if (boolean15 == False)
            goto INSN_182A2BAB1
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182A2BAB1:

		if (boolean16 == False)
            goto INSN_182A2BAF8
        endif
		ulong local100 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local100, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_182A2BAF8:

		if ( == 0)
            goto INSN_182A2BBDA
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
            goto INSN_182A2BB4C
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_182A2BB4C:

		if (boolean14 == False)
            goto INSN_182A2BB71
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_182A2BB71:

		if (boolean15 == False)
            goto INSN_182A2BB8B
        endif
		ulong local117 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local117, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_182A2BB8B:

		if (boolean16 == False)
            goto INSN_182A2BBCC
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant118

		INSN_182A2BBCC:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_182A2BBDA:

		if ( == 0)
            goto INSN_182A2BC53
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_182A2BC53
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182A2BC53:

		if ( == 0)
            goto INSN_182A2BC96
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_182A2BC96
        endif
		ulong local132 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local132, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_182A2BC96:
		return


