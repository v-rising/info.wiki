Type: Snapshot_cfhbdjggdi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfhbdjggdi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 41 = 41
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_182B32125
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182B32125:

		    if (item == 0)
                goto INSN_182B324F4
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_182B322DE
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_182B32193
            endif

		    if (local37 == 0)
                goto INSN_182B32F45
            endif

		    INSN_182B32193:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B321E2
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B32F65
            endif

		    INSN_182B321E2:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B32232
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B32F85
            endif

		    INSN_182B32232:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B32283
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B32FA5
            endif

		    INSN_182B32283:
		    local37[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_182B322DE:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_182B324BA
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_182B3236E
            endif

		    if (local48 == 0)
                goto INSN_182B32FC5
            endif

		    INSN_182B3236E:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_182B323BD
            endif

		    if (local48 == 0)
                goto INSN_182B32FE5
            endif

		    INSN_182B323BD:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_182B3240A
            endif

		    if (local48 == 0)
                goto INSN_182B33005
            endif

		    INSN_182B3240A:
		    local48[2] = local48

		    if (local48 == 0)
                goto INSN_182B3245B
            endif

		    if (local48 == 0)
                goto INSN_182B33025
            endif

		    INSN_182B3245B:
		    local48[3] = local48

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_182B324BA:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_182B324F4:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_182B325DF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182B325DF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_182B325DF:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_182B32652
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_182B32652:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_182B3268D
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_182B3268D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Boolean door_OpenLeftDoor = this.Door_OpenLeftDoor

		netBuffer.Write(door_OpenLeftDoor) //(Boolean value)
		System.Boolean door_OpenState = this.Door_OpenState

		netBuffer.Write(door_OpenState) //(Boolean value)
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_182B3274C
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_182B3274C:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean4 == False)
            goto INSN_182B32849
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_182B32849:
		ulong local109 = 0

		if (boolean4 == False)
            goto INSN_182B32A82
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local109 > health_MaxRecoveryHealth)
            goto INSN_182B32872
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_182B32A15
        endif

		INSN_182B32872:
		System.Object[] local111 = new System.Object[4]

		if (local111 == 0)
            goto INSN_182B328C7
        endif

		if (local111 == 0)
            goto INSN_182B33045
        endif

		INSN_182B328C7:
		local111[0] = local111

		if (local111 == 0)
            goto INSN_182B3291A
        endif

		if (local111 == 0)
            goto INSN_182B33071
        endif

		INSN_182B3291A:
		local111[1] = local111

		if (local111 == 0)
            goto INSN_182B3296A
        endif

		if (local111 == 0)
            goto INSN_182B33091
        endif

		INSN_182B3296A:
		local111[2] = local111

		if (local111 == 0)
            goto INSN_182B329BA
        endif

		if (local111 == 0)
            goto INSN_182B330B1
        endif

		INSN_182B329BA:
		local111[3] = local111

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local111) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_182B32A15:
		local113 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182B32A28
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_182B32A2B
        endif

		INSN_182B32A28:

		INSN_182B32A2B:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182B32A3F
        endif

		if (local109 <= 100000)
            goto INSN_182B32A42
        endif

		INSN_182B32A3F:
		ulong local120 = 0

		INSN_182B32A42:
		ulong local122 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local120, local122, 100000, local123) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182B32A82:

		if (boolean4 == False)
            goto INSN_182B32A97
        endif

		netBuffer.Write(local120) //(Double source)

		INSN_182B32A97:

		if (boolean4 == False)
            goto INSN_182B32CC4
        endif
		System.Single health_Value = this.Health_Value

		if (local109 > health_Value)
            goto INSN_182B32AB4
        endif

		if (health_Value <= 100000)
            goto INSN_182B32C57
        endif

		INSN_182B32AB4:
		System.Object[] local126 = new System.Object[4]

		if (local126 == 0)
            goto INSN_182B32B09
        endif

		if (local126 == 0)
            goto INSN_182B330D1
        endif

		INSN_182B32B09:
		local126[0] = local126

		if (local126 == 0)
            goto INSN_182B32B5C
        endif

		if (local126 == 0)
            goto INSN_182B330F7
        endif

		INSN_182B32B5C:
		local126[1] = local126

		if (local126 == 0)
            goto INSN_182B32BAC
        endif

		if (local126 == 0)
            goto INSN_182B33117
        endif

		INSN_182B32BAC:
		local126[2] = local126

		if (local126 == 0)
            goto INSN_182B32BFC
        endif

		if (local126 == 0)
            goto INSN_182B33137
        endif

		INSN_182B32BFC:
		local126[3] = local126

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local126) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_182B32C57:
		local128 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182B32C6A
        endif

		if (health_Value2 <= 100000)
            goto INSN_182B32C6D
        endif

		INSN_182B32C6A:

		INSN_182B32C6D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182B32C81
        endif

		if (local109 <= 100000)
            goto INSN_182B32C84
        endif

		INSN_182B32C81:
		ulong local135 = 0

		INSN_182B32C84:
		ulong local137 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local135, local137, 100000, local138) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182B32CC4:
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_182B32CFE
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_182B32CFE:
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_182B32DBB
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_182B32DBB:

		if (string4 == 0)
            goto INSN_182B32DE0
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_182B32DE0:

		if (string4 == 0)
            goto INSN_182B32E01
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_182B32E01:

		if (string4 == 0)
            goto INSN_182B32E3A
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_182B32E3A:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_182B32EBC
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_182B32EBC:
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_182B32F05
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_182B32F05:
		return
		throw new System.NullReferenceException()

		INSN_182B32F45:

		INSN_182B32F65:

		INSN_182B32F85:

		INSN_182B32FA5:

		INSN_182B32FC5:

		INSN_182B32FE5:

		INSN_182B33005:

		INSN_182B33025:

		INSN_182B33045:

		INSN_182B33071:

		INSN_182B33091:

		INSN_182B330B1:

		INSN_182B330D1:

		INSN_182B330F7:

		INSN_182B33117:

		INSN_182B33137:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfhbdjggdi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 13) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_182B31834
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182B31834:

		    if (boolean3 == False)
                goto INSN_182B3187A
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

		    INSN_182B3187A:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_182B3195C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachToParentsBuffer.Clear()

		if (int324 <= 0)
            goto INSN_182B3195C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_182B3195C:

		if ( == 0)
            goto INSN_182B319D0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182B319D0
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local62 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_182B319D0:
		ulong local63 = 0

		if ( == 0)
            goto INSN_182B319F8
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182B319F8
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_182B319F8:

		if ( == 0)
            goto INSN_182B31A0D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_182B31A0D:

		if ( == 0)
            goto INSN_182B31A30
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Door_OpenLeftDoor = boolean8

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.Door_OpenState = boolean9

		INSN_182B31A30:

		if ( == 0)
            goto INSN_182B31ADB
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean11

		if (boolean10 == False)
            goto INSN_182B31AB1
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B31AB1:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean14

		INSN_182B31ADB:

		if ( == 0)
            goto INSN_182B31BFB
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean19

		if (boolean15 == False)
            goto INSN_182B31B58
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_182B31B58:

		if (boolean16 == False)
            goto INSN_182B31B9F
        endif
		ulong local103 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local103, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_182B31B9F:

		if (boolean17 == False)
            goto INSN_182B31BB4
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182B31BB4:

		if (boolean18 == False)
            goto INSN_182B31BFB
        endif
		ulong local107 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local107, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_182B31BFB:

		if ( == 0)
            goto INSN_182B31C1E
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_182B31C1E
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_182B31C1E:

		if ( == 0)
            goto INSN_182B31C33
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean21

		INSN_182B31C33:

		if ( == 0)
            goto INSN_182B31D15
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
            goto INSN_182B31C87
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_182B31C87:

		if (boolean16 == False)
            goto INSN_182B31CAC
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_182B31CAC:

		if (boolean17 == False)
            goto INSN_182B31CC6
        endif
		ulong local130 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local130, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_182B31CC6:

		if (boolean18 == False)
            goto INSN_182B31D07
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant128

		INSN_182B31D07:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_182B31D15:

		if ( == 0)
            goto INSN_182B31D8E
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_182B31D8E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B31D8E:

		if ( == 0)
            goto INSN_182B31DD1
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_182B31DD1
        endif
		ulong local145 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local145, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_182B31DD1:
		return


