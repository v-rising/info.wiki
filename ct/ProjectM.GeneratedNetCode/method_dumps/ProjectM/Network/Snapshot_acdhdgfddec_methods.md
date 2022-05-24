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
                goto INSN_184FB22BF
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184FB22BF:

		    if (item == 0)
                goto INSN_184FB268B
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184FB2480
            endif
		    System.Object[] local32 = new System.Object[4]

		    if (local32 == 0)
                goto INSN_184FB2330
            endif

		    if (local32 == 0)
                goto INSN_184FB2F88
            endif

		    INSN_184FB2330:
		    local32[0] = local32
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184FB237F
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184FB2FA8
            endif

		    INSN_184FB237F:
		    local32[1] = castleAreaConnection_ChunkId2
		    ulong local35 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184FB23CF
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184FB2FC8
            endif

		    INSN_184FB23CF:
		    local32[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184FB2420
            endif

		    if (40 == 0)
                goto INSN_184FB2FE8
            endif

		    INSN_184FB2420:
		    local32[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184FB2480:
		    ulong local40 = 0
		    ulong local41 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local41, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184FB2655
            endif
		    System.Object[] local43 = new System.Object[4]

		    if (local43 == 0)
                goto INSN_184FB2508
            endif

		    if (local43 == 0)
                goto INSN_184FB3008
            endif

		    INSN_184FB2508:
		    local43[0] = local43
		      = this.

		    if (local43 == 0)
                goto INSN_184FB2557
            endif

		    if (local43 == 0)
                goto INSN_184FB3028
            endif

		    INSN_184FB2557:
		    local43[1] = local43

		    if (local43 == 0)
                goto INSN_184FB25A4
            endif

		    if (local43 == 0)
                goto INSN_184FB3048
            endif

		    INSN_184FB25A4:
		    local43[2] = local43

		    if (40 == 0)
                goto INSN_184FB25F5
            endif

		    if (40 == 0)
                goto INSN_184FB3068
            endif

		    INSN_184FB25F5:
		    local43[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184FB2655:
		    ulong local48 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local48, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184FB268B:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184FB2715
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184FB2715
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184FB2715:

		if (item == 0)
            goto INSN_184FB274F
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_184FB274F
        endif

		netBuffer.Write(boolean2) //(Double source)

		INSN_184FB274F:

		if (item == 0)
            goto INSN_184FB2763
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184FB2763:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean2 == False)
            goto INSN_184FB27E8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184FB27E8:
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
            goto INSN_184FB28E2
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184FB28E2:
		ulong local92 = 0

		if (boolean3 == False)
            goto INSN_184FB2B1A
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local92 > health_MaxRecoveryHealth)
            goto INSN_184FB290B
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184FB2AAD
        endif

		INSN_184FB290B:
		System.Object[] local94 = new System.Object[4]

		if (local94 == 0)
            goto INSN_184FB295F
        endif

		if (local94 == 0)
            goto INSN_184FB3088
        endif

		INSN_184FB295F:
		local94[0] = local94

		if (local94 == 0)
            goto INSN_184FB29B2
        endif

		if (local94 == 0)
            goto INSN_184FB30B4
        endif

		INSN_184FB29B2:
		local94[1] = local94

		if (local94 == 0)
            goto INSN_184FB2A02
        endif

		if (local94 == 0)
            goto INSN_184FB30D4
        endif

		INSN_184FB2A02:
		local94[2] = local94

		if (local94 == 0)
            goto INSN_184FB2A52
        endif

		if (local94 == 0)
            goto INSN_184FB30F4
        endif

		INSN_184FB2A52:
		local94[3] = local94

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local94) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184FB2AAD:
		local96 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184FB2AC0
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184FB2AC3
        endif

		INSN_184FB2AC0:

		INSN_184FB2AC3:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184FB2AD7
        endif

		if (local92 <= 100000)
            goto INSN_184FB2ADA
        endif

		INSN_184FB2AD7:
		ulong local103 = 0

		INSN_184FB2ADA:
		ulong local105 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local105, 100000, local106) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FB2B1A:

		if (boolean3 == False)
            goto INSN_184FB2B2F
        endif

		netBuffer.Write(local103) //(Double source)

		INSN_184FB2B2F:

		if (boolean3 == False)
            goto INSN_184FB2D5B
        endif
		System.Single health_Value = this.Health_Value

		if (local92 > health_Value)
            goto INSN_184FB2B4C
        endif

		if (health_Value <= 100000)
            goto INSN_184FB2CEE
        endif

		INSN_184FB2B4C:
		System.Object[] local109 = new System.Object[4]

		if (local109 == 0)
            goto INSN_184FB2BA0
        endif

		if (local109 == 0)
            goto INSN_184FB3114
        endif

		INSN_184FB2BA0:
		local109[0] = local109

		if (local109 == 0)
            goto INSN_184FB2BF3
        endif

		if (local109 == 0)
            goto INSN_184FB313A
        endif

		INSN_184FB2BF3:
		local109[1] = local109

		if (local109 == 0)
            goto INSN_184FB2C43
        endif

		if (local109 == 0)
            goto INSN_184FB315A
        endif

		INSN_184FB2C43:
		local109[2] = local109

		if (local109 == 0)
            goto INSN_184FB2C93
        endif

		if (local109 == 0)
            goto INSN_184FB317A
        endif

		INSN_184FB2C93:
		local109[3] = local109

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local109) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_184FB2CEE:
		local111 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184FB2D01
        endif

		if (health_Value2 <= 100000)
            goto INSN_184FB2D04
        endif

		INSN_184FB2D01:

		INSN_184FB2D04:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184FB2D18
        endif

		if (local92 <= 100000)
            goto INSN_184FB2D1B
        endif

		INSN_184FB2D18:
		ulong local118 = 0

		INSN_184FB2D1B:
		ulong local120 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local118, local120, 100000, local121) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FB2D5B:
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
            goto INSN_184FB2E03
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184FB2E03:

		if (string4 == 0)
            goto INSN_184FB2E28
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184FB2E28:

		if (string4 == 0)
            goto INSN_184FB2E49
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184FB2E49:

		if (string4 == 0)
            goto INSN_184FB2E81
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184FB2E81:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184FB2F02
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184FB2F02:
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184FB2F4B
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184FB2F4B:
		return
		throw new System.NullReferenceException()

		INSN_184FB2F88:

		INSN_184FB2FA8:

		INSN_184FB2FC8:

		INSN_184FB2FE8:

		INSN_184FB3008:

		INSN_184FB3028:

		INSN_184FB3048:

		INSN_184FB3068:

		INSN_184FB3088:

		INSN_184FB30B4:

		INSN_184FB30D4:

		INSN_184FB30F4:

		INSN_184FB3114:

		INSN_184FB313A:

		INSN_184FB315A:

		INSN_184FB317A:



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
                goto INSN_184FB1B5B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184FB1B5B:

		    if (boolean3 == False)
                goto INSN_184FB1B9F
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

		    INSN_184FB1B9F:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_184FB1C23
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184FB1C23
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FB1C23:

		if (local3 == 0)
            goto INSN_184FB1C4B
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184FB1C4B
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184FB1C4B:

		if (local3 == 0)
            goto INSN_184FB1C5E
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184FB1C5E:

		if ( == 0)
            goto INSN_184FB1D0D
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184FB1CE3
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FB1CE3:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_184FB1D0D:

		if ( == 0)
            goto INSN_184FB1E35
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_184FB1D8A
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184FB1D8A:

		if (boolean14 == False)
            goto INSN_184FB1DD5
        endif
		ulong local83 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local83, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184FB1DD5:

		if (boolean15 == False)
            goto INSN_184FB1DEA
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184FB1DEA:

		if (boolean16 == False)
            goto INSN_184FB1E35
        endif
		ulong local88 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local88, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184FB1E35:

		if ( == 0)
            goto INSN_184FB1F17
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
            goto INSN_184FB1E89
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184FB1E89:

		if (boolean14 == False)
            goto INSN_184FB1EAE
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184FB1EAE:

		if (boolean15 == False)
            goto INSN_184FB1EC8
        endif
		ulong local106 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local106, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_184FB1EC8:

		if (boolean16 == False)
            goto INSN_184FB1F09
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant100

		INSN_184FB1F09:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_184FB1F17:

		if ( == 0)
            goto INSN_184FB1F94
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184FB1F94
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FB1F94:

		if ( == 0)
            goto INSN_184FB1FD5
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_184FB1FD5
        endif
		ulong local122 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local122, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_184FB1FD5:
		return


