Type: Snapshot_acdhdgfddec


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdhdgfddec
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 33 = 33
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 9) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1837F62BF
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1837F62BF:

		    if (item == 0)
                goto INSN_1837F668B
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1837F6480
            endif
		    System.Object[] local32 = new System.Object[4]

		    if (local32 == 0)
                goto INSN_1837F6330
            endif

		    if (local32 == 0)
                goto INSN_1837F6F88
            endif

		    INSN_1837F6330:
		    local32[0] = local32
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837F637F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837F6FA8
            endif

		    INSN_1837F637F:
		    local32[1] = castleAreaConnection_ChunkId2
		    ulong local35 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837F63CF
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837F6FC8
            endif

		    INSN_1837F63CF:
		    local32[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_1837F6420
            endif

		    if (40 == 0)
                goto INSN_1837F6FE8
            endif

		    INSN_1837F6420:
		    local32[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1837F6480:
		    ulong local40 = 0
		    ulong local41 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local41, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1837F6655
            endif
		    System.Object[] local43 = new System.Object[4]

		    if (local43 == 0)
                goto INSN_1837F6508
            endif

		    if (local43 == 0)
                goto INSN_1837F7008
            endif

		    INSN_1837F6508:
		    local43[0] = local43
		      = this.

		    if (local43 == 0)
                goto INSN_1837F6557
            endif

		    if (local43 == 0)
                goto INSN_1837F7028
            endif

		    INSN_1837F6557:
		    local43[1] = local43

		    if (local43 == 0)
                goto INSN_1837F65A4
            endif

		    if (local43 == 0)
                goto INSN_1837F7048
            endif

		    INSN_1837F65A4:
		    local43[2] = local43

		    if (40 == 0)
                goto INSN_1837F65F5
            endif

		    if (40 == 0)
                goto INSN_1837F7068
            endif

		    INSN_1837F65F5:
		    local43[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1837F6655:
		    ulong local48 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local48, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1837F668B:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1837F6715
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1837F6715
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1837F6715:

		if (item == 0)
            goto INSN_1837F674F
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1837F674F
        endif

		netBuffer.Write(boolean2) //(Double source)

		INSN_1837F674F:

		if (item == 0)
            goto INSN_1837F6763
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_1837F6763:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean2 == False)
            goto INSN_1837F67E8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1837F67E8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1837F68E2
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1837F68E2:
		ulong local92 = 0

		if (boolean3 == False)
            goto INSN_1837F6B1A
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local92 > health_MaxRecoveryHealth)
            goto INSN_1837F690B
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1837F6AAD
        endif

		INSN_1837F690B:
		System.Object[] local94 = new System.Object[4]

		if (local94 == 0)
            goto INSN_1837F695F
        endif

		if (local94 == 0)
            goto INSN_1837F7088
        endif

		INSN_1837F695F:
		local94[0] = local94

		if (local94 == 0)
            goto INSN_1837F69B2
        endif

		if (local94 == 0)
            goto INSN_1837F70B4
        endif

		INSN_1837F69B2:
		local94[1] = local94

		if (local94 == 0)
            goto INSN_1837F6A02
        endif

		if (local94 == 0)
            goto INSN_1837F70D4
        endif

		INSN_1837F6A02:
		local94[2] = local94

		if (local94 == 0)
            goto INSN_1837F6A52
        endif

		if (local94 == 0)
            goto INSN_1837F70F4
        endif

		INSN_1837F6A52:
		local94[3] = local94

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local94) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1837F6AAD:
		local96 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1837F6AC0
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1837F6AC3
        endif

		INSN_1837F6AC0:

		INSN_1837F6AC3:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1837F6AD7
        endif

		if (local92 <= 100000)
            goto INSN_1837F6ADA
        endif

		INSN_1837F6AD7:
		ulong local103 = 0

		INSN_1837F6ADA:
		ulong local105 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local105, 100000, local106) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1837F6B1A:

		if (boolean3 == False)
            goto INSN_1837F6B2F
        endif

		netBuffer.Write(local103) //(Double source)

		INSN_1837F6B2F:

		if (boolean3 == False)
            goto INSN_1837F6D5B
        endif
		System.Single health_Value = this.Health_Value

		if (local92 > health_Value)
            goto INSN_1837F6B4C
        endif

		if (health_Value <= 100000)
            goto INSN_1837F6CEE
        endif

		INSN_1837F6B4C:
		System.Object[] local109 = new System.Object[4]

		if (local109 == 0)
            goto INSN_1837F6BA0
        endif

		if (local109 == 0)
            goto INSN_1837F7114
        endif

		INSN_1837F6BA0:
		local109[0] = local109

		if (local109 == 0)
            goto INSN_1837F6BF3
        endif

		if (local109 == 0)
            goto INSN_1837F713A
        endif

		INSN_1837F6BF3:
		local109[1] = local109

		if (local109 == 0)
            goto INSN_1837F6C43
        endif

		if (local109 == 0)
            goto INSN_1837F715A
        endif

		INSN_1837F6C43:
		local109[2] = local109

		if (local109 == 0)
            goto INSN_1837F6C93
        endif

		if (local109 == 0)
            goto INSN_1837F717A
        endif

		INSN_1837F6C93:
		local109[3] = local109

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local109) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1837F6CEE:
		local111 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1837F6D01
        endif

		if (health_Value2 <= 100000)
            goto INSN_1837F6D04
        endif

		INSN_1837F6D01:

		INSN_1837F6D04:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1837F6D18
        endif

		if (local92 <= 100000)
            goto INSN_1837F6D1B
        endif

		INSN_1837F6D18:
		ulong local118 = 0

		INSN_1837F6D1B:
		ulong local120 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local118, local120, 100000, local121) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1837F6D5B:
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1837F6E03
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1837F6E03:

		if (string4 == 0)
            goto INSN_1837F6E28
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1837F6E28:

		if (string4 == 0)
            goto INSN_1837F6E49
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1837F6E49:

		if (string4 == 0)
            goto INSN_1837F6E81
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1837F6E81:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1837F6F02
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1837F6F02:
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1837F6F4B
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1837F6F4B:
		return
		throw new System.NullReferenceException()

		INSN_1837F6F88:

		INSN_1837F6FA8:

		INSN_1837F6FC8:

		INSN_1837F6FE8:

		INSN_1837F7008:

		INSN_1837F7028:

		INSN_1837F7048:

		INSN_1837F7068:

		INSN_1837F7088:

		INSN_1837F70B4:

		INSN_1837F70D4:

		INSN_1837F70F4:

		INSN_1837F7114:

		INSN_1837F713A:

		INSN_1837F715A:

		INSN_1837F717A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdhdgfddec
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 9) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1837F5B5B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837F5B5B:

		    if (boolean3 == False)
                goto INSN_1837F5B9F
            endif
		    ulong local30 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local30, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local33 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local33, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local36 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local36, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_1837F5B9F:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_1837F5C23
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1837F5C23
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837F5C23:

		if (local3 == 0)
            goto INSN_1837F5C4B
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1837F5C4B
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1837F5C4B:

		if (local3 == 0)
            goto INSN_1837F5C5E
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1837F5C5E:

		if ( == 0)
            goto INSN_1837F5D0D
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_1837F5CE3
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837F5CE3:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1837F5D0D:

		if ( == 0)
            goto INSN_1837F5E35
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_1837F5D8A
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1837F5D8A:

		if (boolean14 == False)
            goto INSN_1837F5DD5
        endif
		ulong local83 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local83, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1837F5DD5:

		if (boolean15 == False)
            goto INSN_1837F5DEA
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1837F5DEA:

		if (boolean16 == False)
            goto INSN_1837F5E35
        endif
		ulong local88 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local88, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1837F5E35:

		if ( == 0)
            goto INSN_1837F5F17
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
            goto INSN_1837F5E89
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1837F5E89:

		if (boolean14 == False)
            goto INSN_1837F5EAE
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1837F5EAE:

		if (boolean15 == False)
            goto INSN_1837F5EC8
        endif
		ulong local106 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local106, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_1837F5EC8:

		if (boolean16 == False)
            goto INSN_1837F5F09
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant100

		INSN_1837F5F09:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_1837F5F17:

		if ( == 0)
            goto INSN_1837F5F94
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1837F5F94
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1837F5F94:

		if ( == 0)
            goto INSN_1837F5FD5
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_1837F5FD5
        endif
		ulong local122 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local122, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_1837F5FD5:
		return


