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
                goto INSN_184F38735
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F38735:

		    if (item == 0)
                goto INSN_184F38B03
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184F388F7
            endif
		    System.Object[] local38 = new System.Object[4]

		    if (local38 == 0)
                goto INSN_184F387A7
            endif

		    if (local38 == 0)
                goto INSN_184F3964F
            endif

		    INSN_184F387A7:
		    local38[0] = local38
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F387F6
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F3966F
            endif

		    INSN_184F387F6:
		    local38[1] = castleAreaConnection_ChunkId2
		    ulong local41 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F38846
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F3968F
            endif

		    INSN_184F38846:
		    local38[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184F38897
            endif

		    if (40 == 0)
                goto INSN_184F396AF
            endif

		    INSN_184F38897:
		    local38[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184F388F7:
		    ulong local46 = 0
		    ulong local47 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local47, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184F38ACD
            endif
		    System.Object[] local49 = new System.Object[4]

		    if (local49 == 0)
                goto INSN_184F38980
            endif

		    if (local49 == 0)
                goto INSN_184F396CF
            endif

		    INSN_184F38980:
		    local49[0] = local49
		      = this.

		    if (local49 == 0)
                goto INSN_184F389CF
            endif

		    if (local49 == 0)
                goto INSN_184F396EF
            endif

		    INSN_184F389CF:
		    local49[1] = local49

		    if (local49 == 0)
                goto INSN_184F38A1C
            endif

		    if (local49 == 0)
                goto INSN_184F3970F
            endif

		    INSN_184F38A1C:
		    local49[2] = local49

		    if (40 == 0)
                goto INSN_184F38A6D
            endif

		    if (40 == 0)
                goto INSN_184F3972F
            endif

		    INSN_184F38A6D:
		    local49[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local49) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184F38ACD:
		    ulong local54 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local54, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184F38B03:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184F38BEF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local63 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184F38BEF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local63 += 1

		System.Int32 length3 = .Length

		INSN_184F38BEF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local71 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184F38CCF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local71 += 1

		System.Int32 length6 = .Length

		INSN_184F38CCF:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184F38D42
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184F38D42:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184F38D89
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184F38D89:
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184F38DC4
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_184F38DC4:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_184F38E5F
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184F38E5F:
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
            goto INSN_184F38F5C
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184F38F5C:
		ulong local120 = 0

		if (boolean5 == False)
            goto INSN_184F39195
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local120 > health_MaxRecoveryHealth)
            goto INSN_184F38F85
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184F39128
        endif

		INSN_184F38F85:
		System.Object[] local122 = new System.Object[4]

		if (local122 == 0)
            goto INSN_184F38FDA
        endif

		if (local122 == 0)
            goto INSN_184F3974F
        endif

		INSN_184F38FDA:
		local122[0] = local122

		if (local122 == 0)
            goto INSN_184F3902D
        endif

		if (local122 == 0)
            goto INSN_184F3977B
        endif

		INSN_184F3902D:
		local122[1] = local122

		if (local122 == 0)
            goto INSN_184F3907D
        endif

		if (local122 == 0)
            goto INSN_184F3979B
        endif

		INSN_184F3907D:
		local122[2] = local122

		if (local122 == 0)
            goto INSN_184F390CD
        endif

		if (local122 == 0)
            goto INSN_184F397BB
        endif

		INSN_184F390CD:
		local122[3] = local122

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local122) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184F39128:
		local124 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184F3913B
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184F3913E
        endif

		INSN_184F3913B:

		INSN_184F3913E:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184F39152
        endif

		if (local120 <= 100000)
            goto INSN_184F39155
        endif

		INSN_184F39152:
		ulong local131 = 0

		INSN_184F39155:
		ulong local133 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local133, 100000, local134) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F39195:

		if (boolean5 == False)
            goto INSN_184F391AA
        endif

		netBuffer.Write(local131) //(Double source)

		INSN_184F391AA:

		if (boolean5 == False)
            goto INSN_184F393D7
        endif
		System.Single health_Value = this.Health_Value

		if (local120 > health_Value)
            goto INSN_184F391C7
        endif

		if (health_Value <= 100000)
            goto INSN_184F3936A
        endif

		INSN_184F391C7:
		System.Object[] local137 = new System.Object[4]

		if (local137 == 0)
            goto INSN_184F3921C
        endif

		if (local137 == 0)
            goto INSN_184F397DB
        endif

		INSN_184F3921C:
		local137[0] = local137

		if (local137 == 0)
            goto INSN_184F3926F
        endif

		if (local137 == 0)
            goto INSN_184F39801
        endif

		INSN_184F3926F:
		local137[1] = local137

		if (local137 == 0)
            goto INSN_184F392BF
        endif

		if (local137 == 0)
            goto INSN_184F39821
        endif

		INSN_184F392BF:
		local137[2] = local137

		if (local137 == 0)
            goto INSN_184F3930F
        endif

		if (local137 == 0)
            goto INSN_184F39841
        endif

		INSN_184F3930F:
		local137[3] = local137

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local137) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_184F3936A:
		local139 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184F3937D
        endif

		if (health_Value2 <= 100000)
            goto INSN_184F39380
        endif

		INSN_184F3937D:

		INSN_184F39380:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184F39394
        endif

		if (local120 <= 100000)
            goto INSN_184F39397
        endif

		INSN_184F39394:
		ulong local146 = 0

		INSN_184F39397:
		ulong local148 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local146, local148, 100000, local149) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F393D7:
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
            goto INSN_184F3947F
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184F3947F:

		if (string4 == 0)
            goto INSN_184F394A4
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184F394A4:

		if (string4 == 0)
            goto INSN_184F394C5
        endif
		System.Int32 3 = 3

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184F394C5:

		if (string4 == 0)
            goto INSN_184F394FE
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184F394FE:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_184F39553
        endif
		System.Int32 31 = 31

		System.Int32 int326 = netBuffer.WriteRangedInteger()

		INSN_184F39553:
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		int325 = int326

		netBuffer.Write(int326) //(Boolean value)

		if (int325 == 0)
            goto INSN_184F395C6
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184F395C6:
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_184F3960F
        endif

		System.Int32 int327 = netBuffer.WriteRangedInteger()

		INSN_184F3960F:
		return
		throw new System.NullReferenceException()

		INSN_184F3964F:

		INSN_184F3966F:

		INSN_184F3968F:

		INSN_184F396AF:

		INSN_184F396CF:

		INSN_184F396EF:

		INSN_184F3970F:

		INSN_184F3972F:

		INSN_184F3974F:

		INSN_184F3977B:

		INSN_184F3979B:

		INSN_184F397BB:

		INSN_184F397DB:

		INSN_184F39801:

		INSN_184F39821:

		INSN_184F39841:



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
                goto INSN_184F37D30
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local34 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F37D30:

		    if (boolean3 == False)
                goto INSN_184F37D7A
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

		    INSN_184F37D7A:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184F37E6B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184F37E6B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_184F37E6B:

		if ( == 0)
            goto INSN_184F37F48
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local62 = 0

		if (int324 <= 0)
            goto INSN_184F37F48
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local62 += 1

		INSN_184F37F48:

		if ( == 0)
            goto INSN_184F37FB7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F37FB7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F37FB7:

		if ( == 0)
            goto INSN_184F37FE1
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184F37FE1
        endif
		ulong local79 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local79, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_184F37FE1:

		if ( == 0)
            goto INSN_184F38006
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184F38006
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184F38006:

		if ( == 0)
            goto INSN_184F3801B
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_184F3801B:

		if ( == 0)
            goto INSN_184F380C9
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_184F3809F
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F3809F:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_184F380C9:

		if ( == 0)
            goto INSN_184F381F1
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_184F38146
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184F38146:

		if (boolean15 == False)
            goto INSN_184F38191
        endif
		ulong local117 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local117, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184F38191:

		if (boolean16 == False)
            goto INSN_184F381A6
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184F381A6:

		if (boolean17 == False)
            goto INSN_184F381F1
        endif
		ulong local122 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local122, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184F381F1:

		if ( == 0)
            goto INSN_184F382D3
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
            goto INSN_184F38245
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184F38245:

		if (boolean15 == False)
            goto INSN_184F3826A
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184F3826A:

		if (boolean16 == False)
            goto INSN_184F38284
        endif
		ulong local140 = 0
		System.Int32 3 = 3

		System.Int32 int329 = netBuffer.ReadRangedInteger(local140, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int329

		INSN_184F38284:

		if (boolean17 == False)
            goto INSN_184F382C5
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant140

		INSN_184F382C5:

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean23

		INSN_184F382D3:

		if ( == 0)
            goto INSN_184F3830A
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_184F3830A
        endif
		ulong local149 = 0
		System.Int32 31 = 31

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local149, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3210

		INSN_184F3830A:

		if ( == 0)
            goto INSN_184F38379
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_184F38379
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F38379:

		if ( == 0)
            goto INSN_184F383BC
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_184F383BC
        endif
		ulong local161 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local161, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3211

		INSN_184F383BC:
		return


