Type: Snapshot_acfkffibjcb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfkffibjcb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 36 = 36
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 11) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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

		if (item != 0)
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184F0054F
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F0054F:

		    if (item == 0)
                goto INSN_184F0091D
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184F00711
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_184F005C1
            endif

		    if (local35 == 0)
                goto INSN_184F01348
            endif

		    INSN_184F005C1:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F00610
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F01368
            endif

		    INSN_184F00610:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F00660
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F01388
            endif

		    INSN_184F00660:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184F006B1
            endif

		    if (40 == 0)
                goto INSN_184F013A8
            endif

		    INSN_184F006B1:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184F00711:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184F008E7
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_184F0079A
            endif

		    if (local46 == 0)
                goto INSN_184F013C8
            endif

		    INSN_184F0079A:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_184F007E9
            endif

		    if (local46 == 0)
                goto INSN_184F013E8
            endif

		    INSN_184F007E9:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_184F00836
            endif

		    if (local46 == 0)
                goto INSN_184F01408
            endif

		    INSN_184F00836:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_184F00887
            endif

		    if (40 == 0)
                goto INSN_184F01428
            endif

		    INSN_184F00887:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184F008E7:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184F0091D:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184F00A0F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184F00A0F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_184F00A0F:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184F00A82
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184F00A82:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184F00ABD
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_184F00ABD:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184F00B58
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184F00B58:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184F00C55
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184F00C55:
		ulong local103 = 0

		if (boolean4 == False)
            goto INSN_184F00E8E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local103 > health_MaxRecoveryHealth)
            goto INSN_184F00C7E
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184F00E21
        endif

		INSN_184F00C7E:
		System.Object[] local105 = new System.Object[4]

		if (local105 == 0)
            goto INSN_184F00CD3
        endif

		if (local105 == 0)
            goto INSN_184F01448
        endif

		INSN_184F00CD3:
		local105[0] = local105

		if (local105 == 0)
            goto INSN_184F00D26
        endif

		if (local105 == 0)
            goto INSN_184F01474
        endif

		INSN_184F00D26:
		local105[1] = local105

		if (local105 == 0)
            goto INSN_184F00D76
        endif

		if (local105 == 0)
            goto INSN_184F01494
        endif

		INSN_184F00D76:
		local105[2] = local105

		if (local105 == 0)
            goto INSN_184F00DC6
        endif

		if (local105 == 0)
            goto INSN_184F014B4
        endif

		INSN_184F00DC6:
		local105[3] = local105

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local105) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184F00E21:
		local107 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184F00E34
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184F00E37
        endif

		INSN_184F00E34:

		INSN_184F00E37:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184F00E4B
        endif

		if (local103 <= 100000)
            goto INSN_184F00E4E
        endif

		INSN_184F00E4B:
		ulong local114 = 0

		INSN_184F00E4E:
		ulong local116 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local114, local116, 100000, local117) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F00E8E:

		if (boolean4 == False)
            goto INSN_184F00EA3
        endif

		netBuffer.Write(local114) //(Double source)

		INSN_184F00EA3:

		if (boolean4 == False)
            goto INSN_184F010D0
        endif
		System.Single health_Value = this.Health_Value

		if (local103 > health_Value)
            goto INSN_184F00EC0
        endif

		if (health_Value <= 100000)
            goto INSN_184F01063
        endif

		INSN_184F00EC0:
		System.Object[] local120 = new System.Object[4]

		if (local120 == 0)
            goto INSN_184F00F15
        endif

		if (local120 == 0)
            goto INSN_184F014D4
        endif

		INSN_184F00F15:
		local120[0] = local120

		if (local120 == 0)
            goto INSN_184F00F68
        endif

		if (local120 == 0)
            goto INSN_184F014FA
        endif

		INSN_184F00F68:
		local120[1] = local120

		if (local120 == 0)
            goto INSN_184F00FB8
        endif

		if (local120 == 0)
            goto INSN_184F0151A
        endif

		INSN_184F00FB8:
		local120[2] = local120

		if (local120 == 0)
            goto INSN_184F01008
        endif

		if (local120 == 0)
            goto INSN_184F0153A
        endif

		INSN_184F01008:
		local120[3] = local120

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local120) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_184F01063:
		local122 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184F01076
        endif

		if (health_Value2 <= 100000)
            goto INSN_184F01079
        endif

		INSN_184F01076:

		INSN_184F01079:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184F0108D
        endif

		if (local103 <= 100000)
            goto INSN_184F01090
        endif

		INSN_184F0108D:
		ulong local129 = 0

		INSN_184F01090:
		ulong local131 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local131, 100000, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F010D0:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184F01116
        endif
		System.Int32 6 = 6

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184F01116:
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		netBuffer.Write(int324) //(Boolean value)

		netBuffer.Write(int324) //(Boolean value)

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184F011BE
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184F011BE:

		if (int324 == 0)
            goto INSN_184F011E3
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184F011E3:

		if (int324 == 0)
            goto INSN_184F01204
        endif
		System.Int32 3 = 3

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184F01204:

		if (int324 == 0)
            goto INSN_184F0123D
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184F0123D:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_184F012BF
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184F012BF:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184F01308
        endif

		System.Int32 int326 = netBuffer.WriteRangedInteger()

		INSN_184F01308:
		return
		throw new System.NullReferenceException()

		INSN_184F01348:

		INSN_184F01368:

		INSN_184F01388:

		INSN_184F013A8:

		INSN_184F013C8:

		INSN_184F013E8:

		INSN_184F01408:

		INSN_184F01428:

		INSN_184F01448:

		INSN_184F01474:

		INSN_184F01494:

		INSN_184F014B4:

		INSN_184F014D4:

		INSN_184F014FA:

		INSN_184F0151A:

		INSN_184F0153A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfkffibjcb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 11) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184EFFCAA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EFFCAA:

		    if (boolean3 == False)
                goto INSN_184EFFCF0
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

		    INSN_184EFFCF0:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_184EFFDDC
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184EFFDDC
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_184EFFDDC:

		if ( == 0)
            goto INSN_184EFFE50
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184EFFE50
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local60 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_184EFFE50:
		ulong local61 = 0

		if ( == 0)
            goto INSN_184EFFE78
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184EFFE78
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184EFFE78:

		if ( == 0)
            goto INSN_184EFFE8D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184EFFE8D:

		if ( == 0)
            goto INSN_184EFFF38
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184EFFF0E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EFFF0E:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_184EFFF38:

		if ( == 0)
            goto INSN_184F00058
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_184EFFFB5
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184EFFFB5:

		if (boolean14 == False)
            goto INSN_184EFFFFC
        endif
		ulong local97 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local97, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184EFFFFC:

		if (boolean15 == False)
            goto INSN_184F00011
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184F00011:

		if (boolean16 == False)
            goto INSN_184F00058
        endif
		ulong local101 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local101, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184F00058:

		if ( == 0)
            goto INSN_184F00082
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_184F00082
        endif
		ulong local106 = 0
		System.Int32 6 = 6

		System.Int32 int326 = netBuffer.ReadRangedInteger(local106, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int326

		INSN_184F00082:

		if ( == 0)
            goto INSN_184F00164
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		boolean13 = boolean19

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean14 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean15 = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		boolean16 = boolean22

		if (boolean13 == False)
            goto INSN_184F000D6
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184F000D6:

		if (boolean14 == False)
            goto INSN_184F000FB
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184F000FB:

		if (boolean15 == False)
            goto INSN_184F00115
        endif
		ulong local123 = 0
		System.Int32 3 = 3

		System.Int32 int327 = netBuffer.ReadRangedInteger(local123, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int327

		INSN_184F00115:

		if (boolean16 == False)
            goto INSN_184F00156
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant123

		INSN_184F00156:

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean23

		INSN_184F00164:

		if ( == 0)
            goto INSN_184F001DD
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_184F001DD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F001DD:

		if ( == 0)
            goto INSN_184F00220
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_184F00220
        endif
		ulong local138 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local138, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int328

		INSN_184F00220:
		return


