Type: Snapshot_aiegffgeig


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aiegffgeig
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 29 = 29
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 10) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
                goto INSN_1835D982C
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835D982C:

		    if (item == 0)
                goto INSN_1835D9BFA
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1835D99EE
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_1835D989E
            endif

		    if (local35 == 0)
                goto INSN_1835DA60F
            endif

		    INSN_1835D989E:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835D98ED
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835DA62F
            endif

		    INSN_1835D98ED:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835D993D
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1835DA64F
            endif

		    INSN_1835D993D:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_1835D998E
            endif

		    if (40 == 0)
                goto INSN_1835DA66F
            endif

		    INSN_1835D998E:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1835D99EE:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_1835D9BC4
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_1835D9A77
            endif

		    if (local46 == 0)
                goto INSN_1835DA68F
            endif

		    INSN_1835D9A77:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_1835D9AC6
            endif

		    if (local46 == 0)
                goto INSN_1835DA6AF
            endif

		    INSN_1835D9AC6:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_1835D9B13
            endif

		    if (local46 == 0)
                goto INSN_1835DA6CF
            endif

		    INSN_1835D9B13:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_1835D9B64
            endif

		    if (40 == 0)
                goto INSN_1835DA6EF
            endif

		    INSN_1835D9B64:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_1835D9BC4:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1835D9BFA:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1835D9CEF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835D9CEF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_1835D9CEF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local68 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1835D9DCF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local68 += 1

		System.Int32 length6 = .Length

		INSN_1835D9DCF:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1835D9E42
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1835D9E42:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1835D9E7D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_1835D9E7D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean4 == False)
            goto INSN_1835D9F62
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1835D9F62:
		ulong local97 = 0

		if (boolean4 == False)
            goto INSN_1835DA19B
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local97 > health_MaxRecoveryHealth)
            goto INSN_1835D9F8B
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1835DA12E
        endif

		INSN_1835D9F8B:
		System.Object[] local99 = new System.Object[4]

		if (local99 == 0)
            goto INSN_1835D9FE0
        endif

		if (local99 == 0)
            goto INSN_1835DA70F
        endif

		INSN_1835D9FE0:
		local99[0] = local99

		if (local99 == 0)
            goto INSN_1835DA033
        endif

		if (local99 == 0)
            goto INSN_1835DA73B
        endif

		INSN_1835DA033:
		local99[1] = local99

		if (local99 == 0)
            goto INSN_1835DA083
        endif

		if (local99 == 0)
            goto INSN_1835DA75B
        endif

		INSN_1835DA083:
		local99[2] = local99

		if (local99 == 0)
            goto INSN_1835DA0D3
        endif

		if (local99 == 0)
            goto INSN_1835DA77B
        endif

		INSN_1835DA0D3:
		local99[3] = local99

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1835DA12E:
		local101 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1835DA141
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1835DA144
        endif

		INSN_1835DA141:

		INSN_1835DA144:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1835DA158
        endif

		if (local97 <= 100000)
            goto INSN_1835DA15B
        endif

		INSN_1835DA158:
		ulong local108 = 0

		INSN_1835DA15B:
		ulong local110 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local108, local110, 100000, local111) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DA19B:

		if (boolean4 == False)
            goto INSN_1835DA1B0
        endif

		netBuffer.Write(local108) //(Double source)

		INSN_1835DA1B0:

		if (boolean4 == False)
            goto INSN_1835DA3DD
        endif
		System.Single health_Value = this.Health_Value

		if (local97 > health_Value)
            goto INSN_1835DA1CD
        endif

		if (health_Value <= 100000)
            goto INSN_1835DA370
        endif

		INSN_1835DA1CD:
		System.Object[] local114 = new System.Object[4]

		if (local114 == 0)
            goto INSN_1835DA222
        endif

		if (local114 == 0)
            goto INSN_1835DA79B
        endif

		INSN_1835DA222:
		local114[0] = local114

		if (local114 == 0)
            goto INSN_1835DA275
        endif

		if (local114 == 0)
            goto INSN_1835DA7C1
        endif

		INSN_1835DA275:
		local114[1] = local114

		if (local114 == 0)
            goto INSN_1835DA2C5
        endif

		if (local114 == 0)
            goto INSN_1835DA7E1
        endif

		INSN_1835DA2C5:
		local114[2] = local114

		if (local114 == 0)
            goto INSN_1835DA315
        endif

		if (local114 == 0)
            goto INSN_1835DA801
        endif

		INSN_1835DA315:
		local114[3] = local114

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local114) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1835DA370:
		local116 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835DA383
        endif

		if (health_Value2 <= 100000)
            goto INSN_1835DA386
        endif

		INSN_1835DA383:

		INSN_1835DA386:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835DA39A
        endif

		if (local97 <= 100000)
            goto INSN_1835DA39D
        endif

		INSN_1835DA39A:
		ulong local123 = 0

		INSN_1835DA39D:
		ulong local125 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local123, local125, 100000, local126) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DA3DD:
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1835DA485
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1835DA485:

		if (string4 == 0)
            goto INSN_1835DA4AA
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1835DA4AA:

		if (string4 == 0)
            goto INSN_1835DA4CB
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1835DA4CB:

		if (string4 == 0)
            goto INSN_1835DA504
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1835DA504:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1835DA586
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1835DA586:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_1835DA5CF
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1835DA5CF:
		return
		throw new System.NullReferenceException()

		INSN_1835DA60F:

		INSN_1835DA62F:

		INSN_1835DA64F:

		INSN_1835DA66F:

		INSN_1835DA68F:

		INSN_1835DA6AF:

		INSN_1835DA6CF:

		INSN_1835DA6EF:

		INSN_1835DA70F:

		INSN_1835DA73B:

		INSN_1835DA75B:

		INSN_1835DA77B:

		INSN_1835DA79B:

		INSN_1835DA7C1:

		INSN_1835DA7E1:

		INSN_1835DA801:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aiegffgeig
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 10) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1835D8F61
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835D8F61:

		    if (boolean3 == False)
                goto INSN_1835D8FAB
            endif
		    ulong local34 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local34, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local37 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local37, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local40 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local40, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_1835D8FAB:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1835D909B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1835D909B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1835D909B:

		if ( == 0)
            goto INSN_1835D9178
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local59 = 0

		if (int324 <= 0)
            goto INSN_1835D9178
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local59 += 1

		INSN_1835D9178:

		if ( == 0)
            goto INSN_1835D91E7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1835D91E7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835D91E7:

		if ( == 0)
            goto INSN_1835D920C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1835D920C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1835D920C:

		if ( == 0)
            goto INSN_1835D9221
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_1835D9221:

		if ( == 0)
            goto INSN_1835D9349
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean12

		if (boolean8 == False)
            goto INSN_1835D929E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1835D929E:

		if (boolean9 == False)
            goto INSN_1835D92E9
        endif
		ulong local94 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_1835D92E9:

		if (boolean10 == False)
            goto INSN_1835D92FE
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1835D92FE:

		if (boolean11 == False)
            goto INSN_1835D9349
        endif
		ulong local99 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local99, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1835D9349:

		if ( == 0)
            goto INSN_1835D942B
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		boolean8 = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		boolean9 = boolean14

		System.Boolean boolean15 = netBuffer.ReadBoolean()
		boolean10 = boolean15

		System.Boolean boolean16 = netBuffer.ReadBoolean()
		boolean11 = boolean16

		if (boolean8 == False)
            goto INSN_1835D939D
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1835D939D:

		if (boolean9 == False)
            goto INSN_1835D93C2
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_1835D93C2:

		if (boolean10 == False)
            goto INSN_1835D93DC
        endif
		ulong local117 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local117, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_1835D93DC:

		if (boolean11 == False)
            goto INSN_1835D941D
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant123

		INSN_1835D941D:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_1835D942B:

		if ( == 0)
            goto INSN_1835D94A7
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_1835D94A7
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835D94A7:

		if ( == 0)
            goto INSN_1835D94EA
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835D94EA
        endif
		ulong local133 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local133, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_1835D94EA:
		return


