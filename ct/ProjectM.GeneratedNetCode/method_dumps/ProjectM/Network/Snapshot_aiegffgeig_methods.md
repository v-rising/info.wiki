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
                goto INSN_184D5C59C
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D5C59C:

		    if (item == 0)
                goto INSN_184D5C96A
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184D5C75E
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_184D5C60E
            endif

		    if (local35 == 0)
                goto INSN_184D5D37F
            endif

		    INSN_184D5C60E:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D5C65D
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D5D39F
            endif

		    INSN_184D5C65D:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D5C6AD
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184D5D3BF
            endif

		    INSN_184D5C6AD:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184D5C6FE
            endif

		    if (40 == 0)
                goto INSN_184D5D3DF
            endif

		    INSN_184D5C6FE:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184D5C75E:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184D5C934
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_184D5C7E7
            endif

		    if (local46 == 0)
                goto INSN_184D5D3FF
            endif

		    INSN_184D5C7E7:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_184D5C836
            endif

		    if (local46 == 0)
                goto INSN_184D5D41F
            endif

		    INSN_184D5C836:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_184D5C883
            endif

		    if (local46 == 0)
                goto INSN_184D5D43F
            endif

		    INSN_184D5C883:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_184D5C8D4
            endif

		    if (40 == 0)
                goto INSN_184D5D45F
            endif

		    INSN_184D5C8D4:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184D5C934:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184D5C96A:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184D5CA5F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184D5CA5F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_184D5CA5F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local68 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184D5CB3F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local68 += 1

		System.Int32 length6 = .Length

		INSN_184D5CB3F:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184D5CBB2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184D5CBB2:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184D5CBED
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_184D5CBED:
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
            goto INSN_184D5CCD2
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184D5CCD2:
		ulong local97 = 0

		if (boolean4 == False)
            goto INSN_184D5CF0B
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local97 > health_MaxRecoveryHealth)
            goto INSN_184D5CCFB
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184D5CE9E
        endif

		INSN_184D5CCFB:
		System.Object[] local99 = new System.Object[4]

		if (local99 == 0)
            goto INSN_184D5CD50
        endif

		if (local99 == 0)
            goto INSN_184D5D47F
        endif

		INSN_184D5CD50:
		local99[0] = local99

		if (local99 == 0)
            goto INSN_184D5CDA3
        endif

		if (local99 == 0)
            goto INSN_184D5D4AB
        endif

		INSN_184D5CDA3:
		local99[1] = local99

		if (local99 == 0)
            goto INSN_184D5CDF3
        endif

		if (local99 == 0)
            goto INSN_184D5D4CB
        endif

		INSN_184D5CDF3:
		local99[2] = local99

		if (local99 == 0)
            goto INSN_184D5CE43
        endif

		if (local99 == 0)
            goto INSN_184D5D4EB
        endif

		INSN_184D5CE43:
		local99[3] = local99

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184D5CE9E:
		local101 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184D5CEB1
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184D5CEB4
        endif

		INSN_184D5CEB1:

		INSN_184D5CEB4:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184D5CEC8
        endif

		if (local97 <= 100000)
            goto INSN_184D5CECB
        endif

		INSN_184D5CEC8:
		ulong local108 = 0

		INSN_184D5CECB:
		ulong local110 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local108, local110, 100000, local111) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D5CF0B:

		if (boolean4 == False)
            goto INSN_184D5CF20
        endif

		netBuffer.Write(local108) //(Double source)

		INSN_184D5CF20:

		if (boolean4 == False)
            goto INSN_184D5D14D
        endif
		System.Single health_Value = this.Health_Value

		if (local97 > health_Value)
            goto INSN_184D5CF3D
        endif

		if (health_Value <= 100000)
            goto INSN_184D5D0E0
        endif

		INSN_184D5CF3D:
		System.Object[] local114 = new System.Object[4]

		if (local114 == 0)
            goto INSN_184D5CF92
        endif

		if (local114 == 0)
            goto INSN_184D5D50B
        endif

		INSN_184D5CF92:
		local114[0] = local114

		if (local114 == 0)
            goto INSN_184D5CFE5
        endif

		if (local114 == 0)
            goto INSN_184D5D531
        endif

		INSN_184D5CFE5:
		local114[1] = local114

		if (local114 == 0)
            goto INSN_184D5D035
        endif

		if (local114 == 0)
            goto INSN_184D5D551
        endif

		INSN_184D5D035:
		local114[2] = local114

		if (local114 == 0)
            goto INSN_184D5D085
        endif

		if (local114 == 0)
            goto INSN_184D5D571
        endif

		INSN_184D5D085:
		local114[3] = local114

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local114) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_184D5D0E0:
		local116 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D5D0F3
        endif

		if (health_Value2 <= 100000)
            goto INSN_184D5D0F6
        endif

		INSN_184D5D0F3:

		INSN_184D5D0F6:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D5D10A
        endif

		if (local97 <= 100000)
            goto INSN_184D5D10D
        endif

		INSN_184D5D10A:
		ulong local123 = 0

		INSN_184D5D10D:
		ulong local125 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local123, local125, 100000, local126) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D5D14D:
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
            goto INSN_184D5D1F5
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184D5D1F5:

		if (string4 == 0)
            goto INSN_184D5D21A
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184D5D21A:

		if (string4 == 0)
            goto INSN_184D5D23B
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184D5D23B:

		if (string4 == 0)
            goto INSN_184D5D274
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184D5D274:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184D5D2F6
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184D5D2F6:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184D5D33F
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184D5D33F:
		return
		throw new System.NullReferenceException()

		INSN_184D5D37F:

		INSN_184D5D39F:

		INSN_184D5D3BF:

		INSN_184D5D3DF:

		INSN_184D5D3FF:

		INSN_184D5D41F:

		INSN_184D5D43F:

		INSN_184D5D45F:

		INSN_184D5D47F:

		INSN_184D5D4AB:

		INSN_184D5D4CB:

		INSN_184D5D4EB:

		INSN_184D5D50B:

		INSN_184D5D531:

		INSN_184D5D551:

		INSN_184D5D571:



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
                goto INSN_184D5BCD1
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D5BCD1:

		    if (boolean3 == False)
                goto INSN_184D5BD1B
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

		    INSN_184D5BD1B:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184D5BE0B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184D5BE0B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_184D5BE0B:

		if ( == 0)
            goto INSN_184D5BEE8
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local59 = 0

		if (int324 <= 0)
            goto INSN_184D5BEE8
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local59 += 1

		INSN_184D5BEE8:

		if ( == 0)
            goto INSN_184D5BF57
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184D5BF57
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D5BF57:

		if ( == 0)
            goto INSN_184D5BF7C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184D5BF7C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184D5BF7C:

		if ( == 0)
            goto INSN_184D5BF91
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184D5BF91:

		if ( == 0)
            goto INSN_184D5C0B9
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean12

		if (boolean8 == False)
            goto INSN_184D5C00E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184D5C00E:

		if (boolean9 == False)
            goto INSN_184D5C059
        endif
		ulong local94 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184D5C059:

		if (boolean10 == False)
            goto INSN_184D5C06E
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184D5C06E:

		if (boolean11 == False)
            goto INSN_184D5C0B9
        endif
		ulong local99 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local99, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184D5C0B9:

		if ( == 0)
            goto INSN_184D5C19B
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
            goto INSN_184D5C10D
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184D5C10D:

		if (boolean9 == False)
            goto INSN_184D5C132
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184D5C132:

		if (boolean10 == False)
            goto INSN_184D5C14C
        endif
		ulong local117 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local117, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_184D5C14C:

		if (boolean11 == False)
            goto INSN_184D5C18D
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant123

		INSN_184D5C18D:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_184D5C19B:

		if ( == 0)
            goto INSN_184D5C217
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_184D5C217
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D5C217:

		if ( == 0)
            goto INSN_184D5C25A
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184D5C25A
        endif
		ulong local133 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local133, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_184D5C25A:
		return


