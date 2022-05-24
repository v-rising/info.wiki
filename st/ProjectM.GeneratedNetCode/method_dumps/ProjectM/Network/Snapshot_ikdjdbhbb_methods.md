Type: Snapshot_ikdjdbhbb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikdjdbhbb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 40 = 40
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 12) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
                goto INSN_18372E7D8
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18372E7D8:

		    if (item == 0)
                goto INSN_18372EBA0
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18372E990
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_18372E845
            endif

		    if (local35 == 0)
                goto INSN_18372F510
            endif

		    INSN_18372E845:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18372E894
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18372F530
            endif

		    INSN_18372E894:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18372E8E4
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18372F550
            endif

		    INSN_18372E8E4:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18372E935
            endif

		    if (40 == 0)
                goto INSN_18372F570
            endif

		    INSN_18372E935:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18372E990:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18372EB67
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_18372EA1C
            endif

		    if (local46 == 0)
                goto INSN_18372F590
            endif

		    INSN_18372EA1C:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_18372EA6B
            endif

		    if (local46 == 0)
                goto INSN_18372F5B0
            endif

		    INSN_18372EA6B:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_18372EAB8
            endif

		    if (local46 == 0)
                goto INSN_18372F5D0
            endif

		    INSN_18372EAB8:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_18372EB09
            endif

		    if (40 == 0)
                goto INSN_18372F5F0
            endif

		    INSN_18372EB09:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18372EB67:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18372EBA0:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18372EC2A
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_18372EC2A
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_18372EC2A:

		if (item == 0)
            goto INSN_18372EC64
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_18372EC64
        endif

		netBuffer.Write(boolean2) //(Double source)

		INSN_18372EC64:

		if (item == 0)
            goto INSN_18372EC78
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_18372EC78:
		System.Boolean door_OpenLeftDoor = this.Door_OpenLeftDoor

		netBuffer.Write(door_OpenLeftDoor) //(Boolean value)
		System.Boolean door_OpenState = this.Door_OpenState

		netBuffer.Write(door_OpenState) //(Boolean value)
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean2 == False)
            goto INSN_18372ED21
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_18372ED21:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18372EE1B
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18372EE1B:
		ulong local99 = 0

		if (boolean3 == False)
            goto INSN_18372F053
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local99 > health_MaxRecoveryHealth)
            goto INSN_18372EE44
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18372EFE6
        endif

		INSN_18372EE44:
		System.Object[] local101 = new System.Object[4]

		if (local101 == 0)
            goto INSN_18372EE98
        endif

		if (local101 == 0)
            goto INSN_18372F610
        endif

		INSN_18372EE98:
		local101[0] = local101

		if (local101 == 0)
            goto INSN_18372EEEB
        endif

		if (local101 == 0)
            goto INSN_18372F63C
        endif

		INSN_18372EEEB:
		local101[1] = local101

		if (local101 == 0)
            goto INSN_18372EF3B
        endif

		if (local101 == 0)
            goto INSN_18372F65C
        endif

		INSN_18372EF3B:
		local101[2] = local101

		if (local101 == 0)
            goto INSN_18372EF8B
        endif

		if (local101 == 0)
            goto INSN_18372F67C
        endif

		INSN_18372EF8B:
		local101[3] = local101

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local101) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18372EFE6:
		local103 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18372EFF9
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18372EFFC
        endif

		INSN_18372EFF9:

		INSN_18372EFFC:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18372F010
        endif

		if (local99 <= 100000)
            goto INSN_18372F013
        endif

		INSN_18372F010:
		ulong local110 = 0

		INSN_18372F013:
		ulong local112 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local112, 100000, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18372F053:

		if (boolean3 == False)
            goto INSN_18372F068
        endif

		netBuffer.Write(local110) //(Double source)

		INSN_18372F068:

		if (boolean3 == False)
            goto INSN_18372F294
        endif
		System.Single health_Value = this.Health_Value

		if (local99 > health_Value)
            goto INSN_18372F085
        endif

		if (health_Value <= 100000)
            goto INSN_18372F227
        endif

		INSN_18372F085:
		System.Object[] local116 = new System.Object[4]

		if (local116 == 0)
            goto INSN_18372F0D9
        endif

		if (local116 == 0)
            goto INSN_18372F69C
        endif

		INSN_18372F0D9:
		local116[0] = local116

		if (local116 == 0)
            goto INSN_18372F12C
        endif

		if (local116 == 0)
            goto INSN_18372F6C2
        endif

		INSN_18372F12C:
		local116[1] = local116

		if (local116 == 0)
            goto INSN_18372F17C
        endif

		if (local116 == 0)
            goto INSN_18372F6E2
        endif

		INSN_18372F17C:
		local116[2] = local116

		if (local116 == 0)
            goto INSN_18372F1CC
        endif

		if (local116 == 0)
            goto INSN_18372F702
        endif

		INSN_18372F1CC:
		local116[3] = local116

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local116) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_18372F227:
		local118 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18372F23A
        endif

		if (health_Value2 <= 100000)
            goto INSN_18372F23D
        endif

		INSN_18372F23A:

		INSN_18372F23D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18372F251
        endif

		if (local99 <= 100000)
            goto INSN_18372F254
        endif

		INSN_18372F251:
		ulong local125 = 0

		INSN_18372F254:
		ulong local127 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local125, local127, 100000, local128) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18372F294:
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18372F2CE
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_18372F2CE:
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18372F38B
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18372F38B:

		if (string4 == 0)
            goto INSN_18372F3B0
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18372F3B0:

		if (string4 == 0)
            goto INSN_18372F3D1
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18372F3D1:

		if (string4 == 0)
            goto INSN_18372F409
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18372F409:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18372F48A
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18372F48A:
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18372F4D3
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18372F4D3:
		return
		throw new System.NullReferenceException()

		INSN_18372F510:

		INSN_18372F530:

		INSN_18372F550:

		INSN_18372F570:

		INSN_18372F590:

		INSN_18372F5B0:

		INSN_18372F5D0:

		INSN_18372F5F0:

		INSN_18372F610:

		INSN_18372F63C:

		INSN_18372F65C:

		INSN_18372F67C:

		INSN_18372F69C:

		INSN_18372F6C2:

		INSN_18372F6E2:

		INSN_18372F702:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikdjdbhbb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 12) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18372DFDA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18372DFDA:

		    if (boolean3 == False)
                goto INSN_18372E01E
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

		    INSN_18372E01E:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_18372E0A2
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18372E0A2
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18372E0A2:

		if (local3 == 0)
            goto INSN_18372E0CA
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18372E0CA
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18372E0CA:

		if (local3 == 0)
            goto INSN_18372E0DD
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18372E0DD:

		if ( == 0)
            goto INSN_18372E100
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Door_OpenLeftDoor = boolean8

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.Door_OpenState = boolean9

		INSN_18372E100:

		if ( == 0)
            goto INSN_18372E1AF
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean11

		if (boolean10 == False)
            goto INSN_18372E185
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18372E185:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean14

		INSN_18372E1AF:

		if ( == 0)
            goto INSN_18372E2D7
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean19

		if (boolean15 == False)
            goto INSN_18372E22C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18372E22C:

		if (boolean16 == False)
            goto INSN_18372E277
        endif
		ulong local90 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18372E277:

		if (boolean17 == False)
            goto INSN_18372E28C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18372E28C:

		if (boolean18 == False)
            goto INSN_18372E2D7
        endif
		ulong local95 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local95, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18372E2D7:

		if ( == 0)
            goto INSN_18372E2FA
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_18372E2FA
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_18372E2FA:

		if ( == 0)
            goto INSN_18372E30F
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean21

		INSN_18372E30F:

		if ( == 0)
            goto INSN_18372E3F1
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
            goto INSN_18372E363
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_18372E363:

		if (boolean16 == False)
            goto INSN_18372E388
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_18372E388:

		if (boolean17 == False)
            goto INSN_18372E3A2
        endif
		ulong local119 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local119, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_18372E3A2:

		if (boolean18 == False)
            goto INSN_18372E3E3
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant110

		INSN_18372E3E3:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_18372E3F1:

		if ( == 0)
            goto INSN_18372E46E
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_18372E46E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18372E46E:

		if ( == 0)
            goto INSN_18372E4AF
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_18372E4AF
        endif
		ulong local135 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local135, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_18372E4AF:
		return


