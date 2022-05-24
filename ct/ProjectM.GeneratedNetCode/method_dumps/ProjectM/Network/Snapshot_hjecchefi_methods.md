Type: Snapshot_hjecchefi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hjecchefi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 42 = 42
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 14) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_183C8EEE8
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183C8EEE8:

		    if (item == 0)
                goto INSN_183C8F2B7
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_183C8F0A1
            endif
		    System.Object[] local39 = new System.Object[4]

		    if (local39 == 0)
                goto INSN_183C8EF56
            endif

		    if (local39 == 0)
                goto INSN_183C8FDE5
            endif

		    INSN_183C8EF56:
		    local39[0] = local39
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183C8EFA5
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183C8FE05
            endif

		    INSN_183C8EFA5:
		    local39[1] = castleAreaConnection_ChunkId2
		    ulong local42 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183C8EFF5
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183C8FE25
            endif

		    INSN_183C8EFF5:
		    local39[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183C8F046
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183C8FE45
            endif

		    INSN_183C8F046:
		    local39[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local39) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_183C8F0A1:
		    ulong local47 = 0
		    ulong local48 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local48, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_183C8F27D
            endif
		    System.Object[] local50 = new System.Object[4]

		    if (local50 == 0)
                goto INSN_183C8F131
            endif

		    if (local50 == 0)
                goto INSN_183C8FE65
            endif

		    INSN_183C8F131:
		    local50[0] = local50
		      = this.

		    if (local50 == 0)
                goto INSN_183C8F180
            endif

		    if (local50 == 0)
                goto INSN_183C8FE85
            endif

		    INSN_183C8F180:
		    local50[1] = local50

		    if (local50 == 0)
                goto INSN_183C8F1CD
            endif

		    if (local50 == 0)
                goto INSN_183C8FEA5
            endif

		    INSN_183C8F1CD:
		    local50[2] = local50

		    if (local50 == 0)
                goto INSN_183C8F21E
            endif

		    if (local50 == 0)
                goto INSN_183C8FEC5
            endif

		    INSN_183C8F21E:
		    local50[3] = local50

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local50) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_183C8F27D:
		    ulong local55 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local55, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_183C8F2B7:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_183C8F39F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local64 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183C8F39F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local64 += 1

		System.Int32 length3 = .Length

		INSN_183C8F39F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local72 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_183C8F47F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local72 += 1

		System.Int32 length6 = .Length

		INSN_183C8F47F:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_183C8F4F2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_183C8F4F2:
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_183C8F52D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_183C8F52D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Boolean door_OpenLeftDoor = this.Door_OpenLeftDoor

		netBuffer.Write(door_OpenLeftDoor) //(Boolean value)
		System.Boolean door_OpenState = this.Door_OpenState

		netBuffer.Write(door_OpenState) //(Boolean value)
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_183C8F5EC
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183C8F5EC:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_183C8F6E9
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_183C8F6E9:
		ulong local119 = 0

		if (boolean5 == False)
            goto INSN_183C8F922
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local119 > health_MaxRecoveryHealth)
            goto INSN_183C8F712
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_183C8F8B5
        endif

		INSN_183C8F712:
		System.Object[] local121 = new System.Object[4]

		if (local121 == 0)
            goto INSN_183C8F767
        endif

		if (local121 == 0)
            goto INSN_183C8FEE5
        endif

		INSN_183C8F767:
		local121[0] = local121

		if (local121 == 0)
            goto INSN_183C8F7BA
        endif

		if (local121 == 0)
            goto INSN_183C8FF11
        endif

		INSN_183C8F7BA:
		local121[1] = local121

		if (local121 == 0)
            goto INSN_183C8F80A
        endif

		if (local121 == 0)
            goto INSN_183C8FF31
        endif

		INSN_183C8F80A:
		local121[2] = local121

		if (local121 == 0)
            goto INSN_183C8F85A
        endif

		if (local121 == 0)
            goto INSN_183C8FF51
        endif

		INSN_183C8F85A:
		local121[3] = local121

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local121) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_183C8F8B5:
		local123 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183C8F8C8
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_183C8F8CB
        endif

		INSN_183C8F8C8:

		INSN_183C8F8CB:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_183C8F8DF
        endif

		if (local119 <= 100000)
            goto INSN_183C8F8E2
        endif

		INSN_183C8F8DF:
		ulong local130 = 0

		INSN_183C8F8E2:
		ulong local132 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local130, local132, 100000, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183C8F922:

		if (boolean5 == False)
            goto INSN_183C8F937
        endif

		netBuffer.Write(local130) //(Double source)

		INSN_183C8F937:

		if (boolean5 == False)
            goto INSN_183C8FB64
        endif
		System.Single health_Value = this.Health_Value

		if (local119 > health_Value)
            goto INSN_183C8F954
        endif

		if (health_Value <= 100000)
            goto INSN_183C8FAF7
        endif

		INSN_183C8F954:
		System.Object[] local136 = new System.Object[4]

		if (local136 == 0)
            goto INSN_183C8F9A9
        endif

		if (local136 == 0)
            goto INSN_183C8FF71
        endif

		INSN_183C8F9A9:
		local136[0] = local136

		if (local136 == 0)
            goto INSN_183C8F9FC
        endif

		if (local136 == 0)
            goto INSN_183C8FF97
        endif

		INSN_183C8F9FC:
		local136[1] = local136

		if (local136 == 0)
            goto INSN_183C8FA4C
        endif

		if (local136 == 0)
            goto INSN_183C8FFB7
        endif

		INSN_183C8FA4C:
		local136[2] = local136

		if (local136 == 0)
            goto INSN_183C8FA9C
        endif

		if (local136 == 0)
            goto INSN_183C8FFD7
        endif

		INSN_183C8FA9C:
		local136[3] = local136

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local136) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_183C8FAF7:
		local138 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183C8FB0A
        endif

		if (health_Value2 <= 100000)
            goto INSN_183C8FB0D
        endif

		INSN_183C8FB0A:

		INSN_183C8FB0D:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183C8FB21
        endif

		if (local119 <= 100000)
            goto INSN_183C8FB24
        endif

		INSN_183C8FB21:
		ulong local145 = 0

		INSN_183C8FB24:
		ulong local147 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local145, local147, 100000, local148) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183C8FB64:
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_183C8FB9E
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_183C8FB9E:
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_183C8FC5B
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_183C8FC5B:

		if (string4 == 0)
            goto INSN_183C8FC80
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_183C8FC80:

		if (string4 == 0)
            goto INSN_183C8FCA1
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_183C8FCA1:

		if (string4 == 0)
            goto INSN_183C8FCDA
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_183C8FCDA:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_183C8FD5C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_183C8FD5C:
		System.Int32 41 = 41

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_183C8FDA5
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_183C8FDA5:
		return
		throw new System.NullReferenceException()

		INSN_183C8FDE5:

		INSN_183C8FE05:

		INSN_183C8FE25:

		INSN_183C8FE45:

		INSN_183C8FE65:

		INSN_183C8FE85:

		INSN_183C8FEA5:

		INSN_183C8FEC5:

		INSN_183C8FEE5:

		INSN_183C8FF11:

		INSN_183C8FF31:

		INSN_183C8FF51:

		INSN_183C8FF71:

		INSN_183C8FF97:

		INSN_183C8FFB7:

		INSN_183C8FFD7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hjecchefi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 14) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_183C8E4D5
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local35 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C8E4D5:

		    if (boolean3 == False)
                goto INSN_183C8E51F
            endif
		    ulong local38 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local38, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local41 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local41, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local44 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local44, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_183C8E51F:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_183C8E60B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_183C8E60B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_183C8E60B:

		if ( == 0)
            goto INSN_183C8E6E8
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local63 = 0

		if (int324 <= 0)
            goto INSN_183C8E6E8
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local63 += 1

		INSN_183C8E6E8:

		if ( == 0)
            goto INSN_183C8E757
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183C8E757
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C8E757:

		if ( == 0)
            goto INSN_183C8E77C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183C8E77C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_183C8E77C:

		if ( == 0)
            goto INSN_183C8E791
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_183C8E791:

		if ( == 0)
            goto INSN_183C8E7B4
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Door_OpenLeftDoor = boolean8

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.Door_OpenState = boolean9

		INSN_183C8E7B4:

		if ( == 0)
            goto INSN_183C8E862
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean11

		if (boolean10 == False)
            goto INSN_183C8E838
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C8E838:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean14

		INSN_183C8E862:

		if ( == 0)
            goto INSN_183C8E98A
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean19

		if (boolean15 == False)
            goto INSN_183C8E8DF
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_183C8E8DF:

		if (boolean16 == False)
            goto INSN_183C8E92A
        endif
		ulong local117 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local117, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_183C8E92A:

		if (boolean17 == False)
            goto INSN_183C8E93F
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183C8E93F:

		if (boolean18 == False)
            goto INSN_183C8E98A
        endif
		ulong local122 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local122, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_183C8E98A:

		if ( == 0)
            goto INSN_183C8E9AD
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_183C8E9AD
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_183C8E9AD:

		if ( == 0)
            goto INSN_183C8E9C2
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean21

		INSN_183C8E9C2:

		if ( == 0)
            goto INSN_183C8EAA4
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
            goto INSN_183C8EA16
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_183C8EA16:

		if (boolean16 == False)
            goto INSN_183C8EA3B
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_183C8EA3B:

		if (boolean17 == False)
            goto INSN_183C8EA55
        endif
		ulong local146 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local146, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_183C8EA55:

		if (boolean18 == False)
            goto INSN_183C8EA96
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant143

		INSN_183C8EA96:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_183C8EAA4:

		if ( == 0)
            goto INSN_183C8EB20
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_183C8EB20
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C8EB20:

		if ( == 0)
            goto INSN_183C8EB63
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_183C8EB63
        endif
		ulong local162 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local162, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_183C8EB63:
		return


