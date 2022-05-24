Type: Snapshot_cdifbbjkjh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdifbbjkjh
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
                goto INSN_18432B15F
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18432B15F:

		    if (item == 0)
                goto INSN_18432B52D
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18432B321
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_18432B1D1
            endif

		    if (local35 == 0)
                goto INSN_18432BF4C
            endif

		    INSN_18432B1D1:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18432B220
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18432BF6C
            endif

		    INSN_18432B220:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18432B270
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18432BF8C
            endif

		    INSN_18432B270:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18432B2C1
            endif

		    if (40 == 0)
                goto INSN_18432BFAC
            endif

		    INSN_18432B2C1:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18432B321:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18432B4F7
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_18432B3AA
            endif

		    if (local46 == 0)
                goto INSN_18432BFCC
            endif

		    INSN_18432B3AA:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_18432B3F9
            endif

		    if (local46 == 0)
                goto INSN_18432BFEC
            endif

		    INSN_18432B3F9:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_18432B446
            endif

		    if (local46 == 0)
                goto INSN_18432C00C
            endif

		    INSN_18432B446:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_18432B497
            endif

		    if (40 == 0)
                goto INSN_18432C02C
            endif

		    INSN_18432B497:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18432B4F7:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18432B52D:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18432B61F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18432B61F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_18432B61F:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_18432B692
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_18432B692:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18432B6CD
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_18432B6CD:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_18432B768
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18432B768:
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
            goto INSN_18432B865
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18432B865:
		ulong local103 = 0

		if (boolean4 == False)
            goto INSN_18432BA9E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local103 > health_MaxRecoveryHealth)
            goto INSN_18432B88E
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18432BA31
        endif

		INSN_18432B88E:
		System.Object[] local105 = new System.Object[4]

		if (local105 == 0)
            goto INSN_18432B8E3
        endif

		if (local105 == 0)
            goto INSN_18432C04C
        endif

		INSN_18432B8E3:
		local105[0] = local105

		if (local105 == 0)
            goto INSN_18432B936
        endif

		if (local105 == 0)
            goto INSN_18432C078
        endif

		INSN_18432B936:
		local105[1] = local105

		if (local105 == 0)
            goto INSN_18432B986
        endif

		if (local105 == 0)
            goto INSN_18432C098
        endif

		INSN_18432B986:
		local105[2] = local105

		if (local105 == 0)
            goto INSN_18432B9D6
        endif

		if (local105 == 0)
            goto INSN_18432C0B8
        endif

		INSN_18432B9D6:
		local105[3] = local105

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local105) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18432BA31:
		local107 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18432BA44
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18432BA47
        endif

		INSN_18432BA44:

		INSN_18432BA47:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18432BA5B
        endif

		if (local103 <= 100000)
            goto INSN_18432BA5E
        endif

		INSN_18432BA5B:
		ulong local114 = 0

		INSN_18432BA5E:
		ulong local116 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local114, local116, 100000, local117) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18432BA9E:

		if (boolean4 == False)
            goto INSN_18432BAB3
        endif

		netBuffer.Write(local114) //(Double source)

		INSN_18432BAB3:

		if (boolean4 == False)
            goto INSN_18432BCE0
        endif
		System.Single health_Value = this.Health_Value

		if (local103 > health_Value)
            goto INSN_18432BAD0
        endif

		if (health_Value <= 100000)
            goto INSN_18432BC73
        endif

		INSN_18432BAD0:
		System.Object[] local120 = new System.Object[4]

		if (local120 == 0)
            goto INSN_18432BB25
        endif

		if (local120 == 0)
            goto INSN_18432C0D8
        endif

		INSN_18432BB25:
		local120[0] = local120

		if (local120 == 0)
            goto INSN_18432BB78
        endif

		if (local120 == 0)
            goto INSN_18432C0FE
        endif

		INSN_18432BB78:
		local120[1] = local120

		if (local120 == 0)
            goto INSN_18432BBC8
        endif

		if (local120 == 0)
            goto INSN_18432C11E
        endif

		INSN_18432BBC8:
		local120[2] = local120

		if (local120 == 0)
            goto INSN_18432BC18
        endif

		if (local120 == 0)
            goto INSN_18432C13E
        endif

		INSN_18432BC18:
		local120[3] = local120

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local120) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_18432BC73:
		local122 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18432BC86
        endif

		if (health_Value2 <= 100000)
            goto INSN_18432BC89
        endif

		INSN_18432BC86:

		INSN_18432BC89:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18432BC9D
        endif

		if (local103 <= 100000)
            goto INSN_18432BCA0
        endif

		INSN_18432BC9D:
		ulong local129 = 0

		INSN_18432BCA0:
		ulong local131 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local131, 100000, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18432BCE0:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18432BD88
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18432BD88:

		if (string4 == 0)
            goto INSN_18432BDAD
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18432BDAD:

		if (string4 == 0)
            goto INSN_18432BDCE
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18432BDCE:

		if (string4 == 0)
            goto INSN_18432BE07
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18432BE07:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18432BE89
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18432BE89:
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18432BED2
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18432BED2:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_18432BF0C
        endif
		System.Byte wallpaper_NotSplit_ActiveIndex = this.Wallpaper_NotSplit_ActiveIndex

		netBuffer.Write(wallpaper_NotSplit_ActiveIndex) //(Byte source)

		INSN_18432BF0C:
		return
		throw new System.NullReferenceException()

		INSN_18432BF4C:

		INSN_18432BF6C:

		INSN_18432BF8C:

		INSN_18432BFAC:

		INSN_18432BFCC:

		INSN_18432BFEC:

		INSN_18432C00C:

		INSN_18432C02C:

		INSN_18432C04C:

		INSN_18432C078:

		INSN_18432C098:

		INSN_18432C0B8:

		INSN_18432C0D8:

		INSN_18432C0FE:

		INSN_18432C11E:

		INSN_18432C13E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdifbbjkjh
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
                goto INSN_18432A8BA
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18432A8BA:

		    if (boolean3 == False)
                goto INSN_18432A900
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

		    INSN_18432A900:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_18432A9EC
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_18432A9EC
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_18432A9EC:

		if ( == 0)
            goto INSN_18432AA60
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18432AA60
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local60 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_18432AA60:
		ulong local61 = 0

		if ( == 0)
            goto INSN_18432AA88
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18432AA88
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18432AA88:

		if ( == 0)
            goto INSN_18432AA9D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18432AA9D:

		if ( == 0)
            goto INSN_18432AB48
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_18432AB1E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18432AB1E:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_18432AB48:

		if ( == 0)
            goto INSN_18432AC68
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_18432ABC5
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18432ABC5:

		if (boolean14 == False)
            goto INSN_18432AC0C
        endif
		ulong local97 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local97, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18432AC0C:

		if (boolean15 == False)
            goto INSN_18432AC21
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18432AC21:

		if (boolean16 == False)
            goto INSN_18432AC68
        endif
		ulong local101 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local101, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18432AC68:

		if ( == 0)
            goto INSN_18432AD4A
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		boolean13 = boolean18

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		boolean14 = boolean19

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean15 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean16 = boolean21

		if (boolean13 == False)
            goto INSN_18432ACBC
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_18432ACBC:

		if (boolean14 == False)
            goto INSN_18432ACE1
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_18432ACE1:

		if (boolean15 == False)
            goto INSN_18432ACFB
        endif
		ulong local118 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local118, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_18432ACFB:

		if (boolean16 == False)
            goto INSN_18432AD3C
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant120

		INSN_18432AD3C:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_18432AD4A:

		if ( == 0)
            goto INSN_18432ADC3
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18432ADC3
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18432ADC3:

		if ( == 0)
            goto INSN_18432AE06
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_18432AE06
        endif
		ulong local133 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local133, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_18432AE06:

		if ( == 0)
            goto INSN_18432AE29
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_18432AE29
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.Wallpaper_NotSplit_ActiveIndex = byte2

		INSN_18432AE29:
		return


