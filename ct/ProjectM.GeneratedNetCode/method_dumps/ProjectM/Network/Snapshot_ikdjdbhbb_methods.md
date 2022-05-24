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
                goto INSN_184EC22D8
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EC22D8:

		    if (item == 0)
                goto INSN_184EC26A0
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184EC2490
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_184EC2345
            endif

		    if (local35 == 0)
                goto INSN_184EC3010
            endif

		    INSN_184EC2345:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EC2394
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EC3030
            endif

		    INSN_184EC2394:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EC23E4
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EC3050
            endif

		    INSN_184EC23E4:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184EC2435
            endif

		    if (40 == 0)
                goto INSN_184EC3070
            endif

		    INSN_184EC2435:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184EC2490:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184EC2667
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_184EC251C
            endif

		    if (local46 == 0)
                goto INSN_184EC3090
            endif

		    INSN_184EC251C:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_184EC256B
            endif

		    if (local46 == 0)
                goto INSN_184EC30B0
            endif

		    INSN_184EC256B:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_184EC25B8
            endif

		    if (local46 == 0)
                goto INSN_184EC30D0
            endif

		    INSN_184EC25B8:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_184EC2609
            endif

		    if (40 == 0)
                goto INSN_184EC30F0
            endif

		    INSN_184EC2609:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184EC2667:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184EC26A0:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184EC272A
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184EC272A
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184EC272A:

		if (item == 0)
            goto INSN_184EC2764
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_184EC2764
        endif

		netBuffer.Write(boolean2) //(Double source)

		INSN_184EC2764:

		if (item == 0)
            goto INSN_184EC2778
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184EC2778:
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
            goto INSN_184EC2821
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184EC2821:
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
            goto INSN_184EC291B
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184EC291B:
		ulong local99 = 0

		if (boolean3 == False)
            goto INSN_184EC2B53
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local99 > health_MaxRecoveryHealth)
            goto INSN_184EC2944
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184EC2AE6
        endif

		INSN_184EC2944:
		System.Object[] local101 = new System.Object[4]

		if (local101 == 0)
            goto INSN_184EC2998
        endif

		if (local101 == 0)
            goto INSN_184EC3110
        endif

		INSN_184EC2998:
		local101[0] = local101

		if (local101 == 0)
            goto INSN_184EC29EB
        endif

		if (local101 == 0)
            goto INSN_184EC313C
        endif

		INSN_184EC29EB:
		local101[1] = local101

		if (local101 == 0)
            goto INSN_184EC2A3B
        endif

		if (local101 == 0)
            goto INSN_184EC315C
        endif

		INSN_184EC2A3B:
		local101[2] = local101

		if (local101 == 0)
            goto INSN_184EC2A8B
        endif

		if (local101 == 0)
            goto INSN_184EC317C
        endif

		INSN_184EC2A8B:
		local101[3] = local101

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local101) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184EC2AE6:
		local103 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EC2AF9
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184EC2AFC
        endif

		INSN_184EC2AF9:

		INSN_184EC2AFC:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EC2B10
        endif

		if (local99 <= 100000)
            goto INSN_184EC2B13
        endif

		INSN_184EC2B10:
		ulong local110 = 0

		INSN_184EC2B13:
		ulong local112 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local112, 100000, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EC2B53:

		if (boolean3 == False)
            goto INSN_184EC2B68
        endif

		netBuffer.Write(local110) //(Double source)

		INSN_184EC2B68:

		if (boolean3 == False)
            goto INSN_184EC2D94
        endif
		System.Single health_Value = this.Health_Value

		if (local99 > health_Value)
            goto INSN_184EC2B85
        endif

		if (health_Value <= 100000)
            goto INSN_184EC2D27
        endif

		INSN_184EC2B85:
		System.Object[] local116 = new System.Object[4]

		if (local116 == 0)
            goto INSN_184EC2BD9
        endif

		if (local116 == 0)
            goto INSN_184EC319C
        endif

		INSN_184EC2BD9:
		local116[0] = local116

		if (local116 == 0)
            goto INSN_184EC2C2C
        endif

		if (local116 == 0)
            goto INSN_184EC31C2
        endif

		INSN_184EC2C2C:
		local116[1] = local116

		if (local116 == 0)
            goto INSN_184EC2C7C
        endif

		if (local116 == 0)
            goto INSN_184EC31E2
        endif

		INSN_184EC2C7C:
		local116[2] = local116

		if (local116 == 0)
            goto INSN_184EC2CCC
        endif

		if (local116 == 0)
            goto INSN_184EC3202
        endif

		INSN_184EC2CCC:
		local116[3] = local116

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local116) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_184EC2D27:
		local118 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EC2D3A
        endif

		if (health_Value2 <= 100000)
            goto INSN_184EC2D3D
        endif

		INSN_184EC2D3A:

		INSN_184EC2D3D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EC2D51
        endif

		if (local99 <= 100000)
            goto INSN_184EC2D54
        endif

		INSN_184EC2D51:
		ulong local125 = 0

		INSN_184EC2D54:
		ulong local127 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local125, local127, 100000, local128) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EC2D94:
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184EC2DCE
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184EC2DCE:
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
            goto INSN_184EC2E8B
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184EC2E8B:

		if (string4 == 0)
            goto INSN_184EC2EB0
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184EC2EB0:

		if (string4 == 0)
            goto INSN_184EC2ED1
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184EC2ED1:

		if (string4 == 0)
            goto INSN_184EC2F09
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184EC2F09:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184EC2F8A
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184EC2F8A:
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184EC2FD3
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184EC2FD3:
		return
		throw new System.NullReferenceException()

		INSN_184EC3010:

		INSN_184EC3030:

		INSN_184EC3050:

		INSN_184EC3070:

		INSN_184EC3090:

		INSN_184EC30B0:

		INSN_184EC30D0:

		INSN_184EC30F0:

		INSN_184EC3110:

		INSN_184EC313C:

		INSN_184EC315C:

		INSN_184EC317C:

		INSN_184EC319C:

		INSN_184EC31C2:

		INSN_184EC31E2:

		INSN_184EC3202:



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
                goto INSN_184EC1ADA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EC1ADA:

		    if (boolean3 == False)
                goto INSN_184EC1B1E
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

		    INSN_184EC1B1E:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local3 == 0)
            goto INSN_184EC1BA2
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184EC1BA2
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC1BA2:

		if (local3 == 0)
            goto INSN_184EC1BCA
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184EC1BCA
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184EC1BCA:

		if (local3 == 0)
            goto INSN_184EC1BDD
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184EC1BDD:

		if ( == 0)
            goto INSN_184EC1C00
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Door_OpenLeftDoor = boolean8

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.Door_OpenState = boolean9

		INSN_184EC1C00:

		if ( == 0)
            goto INSN_184EC1CAF
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean11

		if (boolean10 == False)
            goto INSN_184EC1C85
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId3

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC1C85:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean14

		INSN_184EC1CAF:

		if ( == 0)
            goto INSN_184EC1DD7
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean19

		if (boolean15 == False)
            goto INSN_184EC1D2C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184EC1D2C:

		if (boolean16 == False)
            goto INSN_184EC1D77
        endif
		ulong local90 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184EC1D77:

		if (boolean17 == False)
            goto INSN_184EC1D8C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EC1D8C:

		if (boolean18 == False)
            goto INSN_184EC1DD7
        endif
		ulong local95 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local95, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184EC1DD7:

		if ( == 0)
            goto INSN_184EC1DFA
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_184EC1DFA
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184EC1DFA:

		if ( == 0)
            goto INSN_184EC1E0F
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean21

		INSN_184EC1E0F:

		if ( == 0)
            goto INSN_184EC1EF1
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
            goto INSN_184EC1E63
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184EC1E63:

		if (boolean16 == False)
            goto INSN_184EC1E88
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184EC1E88:

		if (boolean17 == False)
            goto INSN_184EC1EA2
        endif
		ulong local119 = 0
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.ReadRangedInteger(local119, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int324

		INSN_184EC1EA2:

		if (boolean18 == False)
            goto INSN_184EC1EE3
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant110

		INSN_184EC1EE3:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_184EC1EF1:

		if ( == 0)
            goto INSN_184EC1F6E
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184EC1F6E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EC1F6E:

		if ( == 0)
            goto INSN_184EC1FAF
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184EC1FAF
        endif
		ulong local135 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local135, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int325

		INSN_184EC1FAF:
		return


