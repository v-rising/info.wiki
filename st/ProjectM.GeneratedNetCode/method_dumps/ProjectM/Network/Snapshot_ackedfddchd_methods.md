Type: Snapshot_ackedfddchd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackedfddchd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 39 = 39
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
                goto INSN_18377D1C5
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18377D1C5:

		    if (item == 0)
                goto INSN_18377D593
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18377D387
            endif
		    System.Object[] local38 = new System.Object[4]

		    if (local38 == 0)
                goto INSN_18377D237
            endif

		    if (local38 == 0)
                goto INSN_18377E0DF
            endif

		    INSN_18377D237:
		    local38[0] = local38
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18377D286
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18377E0FF
            endif

		    INSN_18377D286:
		    local38[1] = castleAreaConnection_ChunkId2
		    ulong local41 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18377D2D6
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18377E11F
            endif

		    INSN_18377D2D6:
		    local38[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18377D327
            endif

		    if (40 == 0)
                goto INSN_18377E13F
            endif

		    INSN_18377D327:
		    local38[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18377D387:
		    ulong local46 = 0
		    ulong local47 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local47, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18377D55D
            endif
		    System.Object[] local49 = new System.Object[4]

		    if (local49 == 0)
                goto INSN_18377D410
            endif

		    if (local49 == 0)
                goto INSN_18377E15F
            endif

		    INSN_18377D410:
		    local49[0] = local49
		      = this.

		    if (local49 == 0)
                goto INSN_18377D45F
            endif

		    if (local49 == 0)
                goto INSN_18377E17F
            endif

		    INSN_18377D45F:
		    local49[1] = local49

		    if (local49 == 0)
                goto INSN_18377D4AC
            endif

		    if (local49 == 0)
                goto INSN_18377E19F
            endif

		    INSN_18377D4AC:
		    local49[2] = local49

		    if (40 == 0)
                goto INSN_18377D4FD
            endif

		    if (40 == 0)
                goto INSN_18377E1BF
            endif

		    INSN_18377D4FD:
		    local49[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local49) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18377D55D:
		    ulong local54 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local54, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18377D593:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18377D67F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local63 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18377D67F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local63 += 1

		System.Int32 length3 = .Length

		INSN_18377D67F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local71 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18377D75F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local71 += 1

		System.Int32 length6 = .Length

		INSN_18377D75F:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18377D7D2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18377D7D2:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18377D819
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18377D819:
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18377D854
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_18377D854:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_18377D8EF
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18377D8EF:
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

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18377D9EC
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18377D9EC:
		ulong local120 = 0

		if (boolean5 == False)
            goto INSN_18377DC25
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local120 > health_MaxRecoveryHealth)
            goto INSN_18377DA15
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18377DBB8
        endif

		INSN_18377DA15:
		System.Object[] local122 = new System.Object[4]

		if (local122 == 0)
            goto INSN_18377DA6A
        endif

		if (local122 == 0)
            goto INSN_18377E1DF
        endif

		INSN_18377DA6A:
		local122[0] = local122

		if (local122 == 0)
            goto INSN_18377DABD
        endif

		if (local122 == 0)
            goto INSN_18377E20B
        endif

		INSN_18377DABD:
		local122[1] = local122

		if (local122 == 0)
            goto INSN_18377DB0D
        endif

		if (local122 == 0)
            goto INSN_18377E22B
        endif

		INSN_18377DB0D:
		local122[2] = local122

		if (local122 == 0)
            goto INSN_18377DB5D
        endif

		if (local122 == 0)
            goto INSN_18377E24B
        endif

		INSN_18377DB5D:
		local122[3] = local122

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local122) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18377DBB8:
		local124 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18377DBCB
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18377DBCE
        endif

		INSN_18377DBCB:

		INSN_18377DBCE:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18377DBE2
        endif

		if (local120 <= 100000)
            goto INSN_18377DBE5
        endif

		INSN_18377DBE2:
		ulong local131 = 0

		INSN_18377DBE5:
		ulong local133 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local133, 100000, local134) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18377DC25:

		if (boolean5 == False)
            goto INSN_18377DC3A
        endif

		netBuffer.Write(local131) //(Double source)

		INSN_18377DC3A:

		if (boolean5 == False)
            goto INSN_18377DE67
        endif
		System.Single health_Value = this.Health_Value

		if (local120 > health_Value)
            goto INSN_18377DC57
        endif

		if (health_Value <= 100000)
            goto INSN_18377DDFA
        endif

		INSN_18377DC57:
		System.Object[] local137 = new System.Object[4]

		if (local137 == 0)
            goto INSN_18377DCAC
        endif

		if (local137 == 0)
            goto INSN_18377E26B
        endif

		INSN_18377DCAC:
		local137[0] = local137

		if (local137 == 0)
            goto INSN_18377DCFF
        endif

		if (local137 == 0)
            goto INSN_18377E291
        endif

		INSN_18377DCFF:
		local137[1] = local137

		if (local137 == 0)
            goto INSN_18377DD4F
        endif

		if (local137 == 0)
            goto INSN_18377E2B1
        endif

		INSN_18377DD4F:
		local137[2] = local137

		if (local137 == 0)
            goto INSN_18377DD9F
        endif

		if (local137 == 0)
            goto INSN_18377E2D1
        endif

		INSN_18377DD9F:
		local137[3] = local137

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local137) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_18377DDFA:
		local139 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18377DE0D
        endif

		if (health_Value2 <= 100000)
            goto INSN_18377DE10
        endif

		INSN_18377DE0D:

		INSN_18377DE10:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18377DE24
        endif

		if (local120 <= 100000)
            goto INSN_18377DE27
        endif

		INSN_18377DE24:
		ulong local146 = 0

		INSN_18377DE27:
		ulong local148 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local146, local148, 100000, local149) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18377DE67:
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18377DF0F
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18377DF0F:

		if (string4 == 0)
            goto INSN_18377DF34
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18377DF34:

		if (string4 == 0)
            goto INSN_18377DF55
        endif
		System.Int32 3 = 3

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18377DF55:

		if (string4 == 0)
            goto INSN_18377DF8E
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18377DF8E:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_18377DFE3
        endif
		System.Int32 31 = 31

		System.Int32 int326 = netBuffer.WriteRangedInteger()

		INSN_18377DFE3:
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		int325 = int326

		netBuffer.Write(int326) //(Boolean value)

		if (int325 == 0)
            goto INSN_18377E056
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18377E056:
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_18377E09F
        endif

		System.Int32 int327 = netBuffer.WriteRangedInteger()

		INSN_18377E09F:
		return
		throw new System.NullReferenceException()

		INSN_18377E0DF:

		INSN_18377E0FF:

		INSN_18377E11F:

		INSN_18377E13F:

		INSN_18377E15F:

		INSN_18377E17F:

		INSN_18377E19F:

		INSN_18377E1BF:

		INSN_18377E1DF:

		INSN_18377E20B:

		INSN_18377E22B:

		INSN_18377E24B:

		INSN_18377E26B:

		INSN_18377E291:

		INSN_18377E2B1:

		INSN_18377E2D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackedfddchd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 13) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18377C7C0
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local34 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18377C7C0:

		    if (boolean3 == False)
                goto INSN_18377C80A
            endif
		    ulong local37 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local37, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local40 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local40, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local43 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local43, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_18377C80A:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18377C8FB
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_18377C8FB
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_18377C8FB:

		if ( == 0)
            goto INSN_18377C9D8
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local62 = 0

		if (int324 <= 0)
            goto INSN_18377C9D8
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local62 += 1

		INSN_18377C9D8:

		if ( == 0)
            goto INSN_18377CA47
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18377CA47
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18377CA47:

		if ( == 0)
            goto INSN_18377CA71
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18377CA71
        endif
		ulong local79 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local79, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_18377CA71:

		if ( == 0)
            goto INSN_18377CA96
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_18377CA96
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18377CA96:

		if ( == 0)
            goto INSN_18377CAAB
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_18377CAAB:

		if ( == 0)
            goto INSN_18377CB59
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_18377CB2F
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18377CB2F:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_18377CB59:

		if ( == 0)
            goto INSN_18377CC81
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_18377CBD6
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18377CBD6:

		if (boolean15 == False)
            goto INSN_18377CC21
        endif
		ulong local117 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local117, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18377CC21:

		if (boolean16 == False)
            goto INSN_18377CC36
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18377CC36:

		if (boolean17 == False)
            goto INSN_18377CC81
        endif
		ulong local122 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local122, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18377CC81:

		if ( == 0)
            goto INSN_18377CD63
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		boolean14 = boolean19

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean15 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean16 = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		boolean17 = boolean22

		if (boolean14 == False)
            goto INSN_18377CCD5
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_18377CCD5:

		if (boolean15 == False)
            goto INSN_18377CCFA
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_18377CCFA:

		if (boolean16 == False)
            goto INSN_18377CD14
        endif
		ulong local140 = 0
		System.Int32 3 = 3

		System.Int32 int329 = netBuffer.ReadRangedInteger(local140, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int329

		INSN_18377CD14:

		if (boolean17 == False)
            goto INSN_18377CD55
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant140

		INSN_18377CD55:

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean23

		INSN_18377CD63:

		if ( == 0)
            goto INSN_18377CD9A
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_18377CD9A
        endif
		ulong local149 = 0
		System.Int32 31 = 31

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local149, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3210

		INSN_18377CD9A:

		if ( == 0)
            goto INSN_18377CE09
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_18377CE09
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18377CE09:

		if ( == 0)
            goto INSN_18377CE4C
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_18377CE4C
        endif
		ulong local161 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local161, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3211

		INSN_18377CE4C:
		return


