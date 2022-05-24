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
                goto INSN_183744FDF
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183744FDF:

		    if (item == 0)
                goto INSN_1837453AD
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_1837451A1
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_183745051
            endif

		    if (local35 == 0)
                goto INSN_183745DD8
            endif

		    INSN_183745051:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837450A0
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183745DF8
            endif

		    INSN_1837450A0:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1837450F0
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_183745E18
            endif

		    INSN_1837450F0:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_183745141
            endif

		    if (40 == 0)
                goto INSN_183745E38
            endif

		    INSN_183745141:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_1837451A1:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_183745377
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_18374522A
            endif

		    if (local46 == 0)
                goto INSN_183745E58
            endif

		    INSN_18374522A:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_183745279
            endif

		    if (local46 == 0)
                goto INSN_183745E78
            endif

		    INSN_183745279:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_1837452C6
            endif

		    if (local46 == 0)
                goto INSN_183745E98
            endif

		    INSN_1837452C6:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_183745317
            endif

		    if (40 == 0)
                goto INSN_183745EB8
            endif

		    INSN_183745317:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_183745377:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1837453AD:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18374549F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18374549F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_18374549F:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_183745512
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_183745512:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18374554D
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_18374554D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_1837455E8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1837455E8:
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
            goto INSN_1837456E5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1837456E5:
		ulong local103 = 0

		if (boolean4 == False)
            goto INSN_18374591E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local103 > health_MaxRecoveryHealth)
            goto INSN_18374570E
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1837458B1
        endif

		INSN_18374570E:
		System.Object[] local105 = new System.Object[4]

		if (local105 == 0)
            goto INSN_183745763
        endif

		if (local105 == 0)
            goto INSN_183745ED8
        endif

		INSN_183745763:
		local105[0] = local105

		if (local105 == 0)
            goto INSN_1837457B6
        endif

		if (local105 == 0)
            goto INSN_183745F04
        endif

		INSN_1837457B6:
		local105[1] = local105

		if (local105 == 0)
            goto INSN_183745806
        endif

		if (local105 == 0)
            goto INSN_183745F24
        endif

		INSN_183745806:
		local105[2] = local105

		if (local105 == 0)
            goto INSN_183745856
        endif

		if (local105 == 0)
            goto INSN_183745F44
        endif

		INSN_183745856:
		local105[3] = local105

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local105) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_1837458B1:
		local107 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1837458C4
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_1837458C7
        endif

		INSN_1837458C4:

		INSN_1837458C7:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1837458DB
        endif

		if (local103 <= 100000)
            goto INSN_1837458DE
        endif

		INSN_1837458DB:
		ulong local114 = 0

		INSN_1837458DE:
		ulong local116 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local114, local116, 100000, local117) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18374591E:

		if (boolean4 == False)
            goto INSN_183745933
        endif

		netBuffer.Write(local114) //(Double source)

		INSN_183745933:

		if (boolean4 == False)
            goto INSN_183745B60
        endif
		System.Single health_Value = this.Health_Value

		if (local103 > health_Value)
            goto INSN_183745950
        endif

		if (health_Value <= 100000)
            goto INSN_183745AF3
        endif

		INSN_183745950:
		System.Object[] local120 = new System.Object[4]

		if (local120 == 0)
            goto INSN_1837459A5
        endif

		if (local120 == 0)
            goto INSN_183745F64
        endif

		INSN_1837459A5:
		local120[0] = local120

		if (local120 == 0)
            goto INSN_1837459F8
        endif

		if (local120 == 0)
            goto INSN_183745F8A
        endif

		INSN_1837459F8:
		local120[1] = local120

		if (local120 == 0)
            goto INSN_183745A48
        endif

		if (local120 == 0)
            goto INSN_183745FAA
        endif

		INSN_183745A48:
		local120[2] = local120

		if (local120 == 0)
            goto INSN_183745A98
        endif

		if (local120 == 0)
            goto INSN_183745FCA
        endif

		INSN_183745A98:
		local120[3] = local120

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local120) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_183745AF3:
		local122 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183745B06
        endif

		if (health_Value2 <= 100000)
            goto INSN_183745B09
        endif

		INSN_183745B06:

		INSN_183745B09:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_183745B1D
        endif

		if (local103 <= 100000)
            goto INSN_183745B20
        endif

		INSN_183745B1D:
		ulong local129 = 0

		INSN_183745B20:
		ulong local131 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local131, 100000, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183745B60:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_183745BA6
        endif
		System.Int32 6 = 6

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_183745BA6:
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
            goto INSN_183745C4E
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_183745C4E:

		if (int324 == 0)
            goto INSN_183745C73
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_183745C73:

		if (int324 == 0)
            goto INSN_183745C94
        endif
		System.Int32 3 = 3

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_183745C94:

		if (int324 == 0)
            goto INSN_183745CCD
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_183745CCD:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_183745D4F
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_183745D4F:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_183745D98
        endif

		System.Int32 int326 = netBuffer.WriteRangedInteger()

		INSN_183745D98:
		return
		throw new System.NullReferenceException()

		INSN_183745DD8:

		INSN_183745DF8:

		INSN_183745E18:

		INSN_183745E38:

		INSN_183745E58:

		INSN_183745E78:

		INSN_183745E98:

		INSN_183745EB8:

		INSN_183745ED8:

		INSN_183745F04:

		INSN_183745F24:

		INSN_183745F44:

		INSN_183745F64:

		INSN_183745F8A:

		INSN_183745FAA:

		INSN_183745FCA:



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
                goto INSN_18374473A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18374473A:

		    if (boolean3 == False)
                goto INSN_183744780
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

		    INSN_183744780:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_18374486C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_18374486C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_18374486C:

		if ( == 0)
            goto INSN_1837448E0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1837448E0
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local60 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_1837448E0:
		ulong local61 = 0

		if ( == 0)
            goto INSN_183744908
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183744908
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_183744908:

		if ( == 0)
            goto INSN_18374491D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18374491D:

		if ( == 0)
            goto INSN_1837449C8
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_18374499E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18374499E:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_1837449C8:

		if ( == 0)
            goto INSN_183744AE8
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_183744A45
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_183744A45:

		if (boolean14 == False)
            goto INSN_183744A8C
        endif
		ulong local97 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local97, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_183744A8C:

		if (boolean15 == False)
            goto INSN_183744AA1
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183744AA1:

		if (boolean16 == False)
            goto INSN_183744AE8
        endif
		ulong local101 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local101, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_183744AE8:

		if ( == 0)
            goto INSN_183744B12
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_183744B12
        endif
		ulong local106 = 0
		System.Int32 6 = 6

		System.Int32 int326 = netBuffer.ReadRangedInteger(local106, 6) //(Int32 min, Int32 max)
		this.PlacementDestroyData_DestroyReason = int326

		INSN_183744B12:

		if ( == 0)
            goto INSN_183744BF4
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
            goto INSN_183744B66
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_183744B66:

		if (boolean14 == False)
            goto INSN_183744B8B
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_183744B8B:

		if (boolean15 == False)
            goto INSN_183744BA5
        endif
		ulong local123 = 0
		System.Int32 3 = 3

		System.Int32 int327 = netBuffer.ReadRangedInteger(local123, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int327

		INSN_183744BA5:

		if (boolean16 == False)
            goto INSN_183744BE6
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant123

		INSN_183744BE6:

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean23

		INSN_183744BF4:

		if ( == 0)
            goto INSN_183744C6D
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_183744C6D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183744C6D:

		if ( == 0)
            goto INSN_183744CB0
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_183744CB0
        endif
		ulong local138 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local138, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int328

		INSN_183744CB0:
		return


