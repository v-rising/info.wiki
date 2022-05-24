Type: Snapshot_kckddchkb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kckddchkb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 35 = 35
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 11) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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
                goto INSN_18373A23F
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18373A23F:

		    if (item == 0)
                goto INSN_18373A60D
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18373A401
            endif
		    System.Object[] local36 = new System.Object[4]

		    if (local36 == 0)
                goto INSN_18373A2B1
            endif

		    if (local36 == 0)
                goto INSN_18373B0D2
            endif

		    INSN_18373A2B1:
		    local36[0] = local36
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373A300
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373B0F2
            endif

		    INSN_18373A300:
		    local36[1] = castleAreaConnection_ChunkId2
		    ulong local39 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373A350
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373B112
            endif

		    INSN_18373A350:
		    local36[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18373A3A1
            endif

		    if (40 == 0)
                goto INSN_18373B132
            endif

		    INSN_18373A3A1:
		    local36[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local36) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18373A401:
		    ulong local44 = 0
		    ulong local45 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local45, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18373A5D7
            endif
		    System.Object[] local47 = new System.Object[4]

		    if (local47 == 0)
                goto INSN_18373A48A
            endif

		    if (local47 == 0)
                goto INSN_18373B152
            endif

		    INSN_18373A48A:
		    local47[0] = local47
		      = this.

		    if (local47 == 0)
                goto INSN_18373A4D9
            endif

		    if (local47 == 0)
                goto INSN_18373B172
            endif

		    INSN_18373A4D9:
		    local47[1] = local47

		    if (local47 == 0)
                goto INSN_18373A526
            endif

		    if (local47 == 0)
                goto INSN_18373B192
            endif

		    INSN_18373A526:
		    local47[2] = local47

		    if (40 == 0)
                goto INSN_18373A577
            endif

		    if (40 == 0)
                goto INSN_18373B1B2
            endif

		    INSN_18373A577:
		    local47[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local47) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18373A5D7:
		    ulong local52 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local52, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18373A60D:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18373A6FF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local61 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18373A6FF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local61 += 1

		System.Int32 length3 = .Length

		INSN_18373A6FF:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local69 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18373A7DF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local69 += 1

		System.Int32 length6 = .Length

		INSN_18373A7DF:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18373A852
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18373A852:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18373A88D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_18373A88D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 19 = 19

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18373A928
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18373A928:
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

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18373AA25
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18373AA25:
		ulong local112 = 0

		if (boolean5 == False)
            goto INSN_18373AC5E
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local112 > health_MaxRecoveryHealth)
            goto INSN_18373AA4E
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18373ABF1
        endif

		INSN_18373AA4E:
		System.Object[] local114 = new System.Object[4]

		if (local114 == 0)
            goto INSN_18373AAA3
        endif

		if (local114 == 0)
            goto INSN_18373B1D2
        endif

		INSN_18373AAA3:
		local114[0] = local114

		if (local114 == 0)
            goto INSN_18373AAF6
        endif

		if (local114 == 0)
            goto INSN_18373B1FE
        endif

		INSN_18373AAF6:
		local114[1] = local114

		if (local114 == 0)
            goto INSN_18373AB46
        endif

		if (local114 == 0)
            goto INSN_18373B21E
        endif

		INSN_18373AB46:
		local114[2] = local114

		if (local114 == 0)
            goto INSN_18373AB96
        endif

		if (local114 == 0)
            goto INSN_18373B23E
        endif

		INSN_18373AB96:
		local114[3] = local114

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local114) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18373ABF1:
		local116 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18373AC04
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18373AC07
        endif

		INSN_18373AC04:

		INSN_18373AC07:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18373AC1B
        endif

		if (local112 <= 100000)
            goto INSN_18373AC1E
        endif

		INSN_18373AC1B:
		ulong local123 = 0

		INSN_18373AC1E:
		ulong local125 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local123, local125, 100000, local126) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18373AC5E:

		if (boolean5 == False)
            goto INSN_18373AC73
        endif

		netBuffer.Write(local123) //(Double source)

		INSN_18373AC73:

		if (boolean5 == False)
            goto INSN_18373AEA0
        endif
		System.Single health_Value = this.Health_Value

		if (local112 > health_Value)
            goto INSN_18373AC90
        endif

		if (health_Value <= 100000)
            goto INSN_18373AE33
        endif

		INSN_18373AC90:
		System.Object[] local129 = new System.Object[4]

		if (local129 == 0)
            goto INSN_18373ACE5
        endif

		if (local129 == 0)
            goto INSN_18373B25E
        endif

		INSN_18373ACE5:
		local129[0] = local129

		if (local129 == 0)
            goto INSN_18373AD38
        endif

		if (local129 == 0)
            goto INSN_18373B284
        endif

		INSN_18373AD38:
		local129[1] = local129

		if (local129 == 0)
            goto INSN_18373AD88
        endif

		if (local129 == 0)
            goto INSN_18373B2A4
        endif

		INSN_18373AD88:
		local129[2] = local129

		if (local129 == 0)
            goto INSN_18373ADD8
        endif

		if (local129 == 0)
            goto INSN_18373B2C4
        endif

		INSN_18373ADD8:
		local129[3] = local129

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local129) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_18373AE33:
		local131 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18373AE46
        endif

		if (health_Value2 <= 100000)
            goto INSN_18373AE49
        endif

		INSN_18373AE46:

		INSN_18373AE49:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18373AE5D
        endif

		if (local112 <= 100000)
            goto INSN_18373AE60
        endif

		INSN_18373AE5D:
		ulong local138 = 0

		INSN_18373AE60:
		ulong local140 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local138, local140, 100000, local141) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18373AEA0:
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
            goto INSN_18373AF48
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18373AF48:

		if (string4 == 0)
            goto INSN_18373AF6D
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18373AF6D:

		if (string4 == 0)
            goto INSN_18373AF8E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18373AF8E:

		if (string4 == 0)
            goto INSN_18373AFC7
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18373AFC7:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18373B049
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18373B049:
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_18373B092
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18373B092:
		return
		throw new System.NullReferenceException()

		INSN_18373B0D2:

		INSN_18373B0F2:

		INSN_18373B112:

		INSN_18373B132:

		INSN_18373B152:

		INSN_18373B172:

		INSN_18373B192:

		INSN_18373B1B2:

		INSN_18373B1D2:

		INSN_18373B1FE:

		INSN_18373B21E:

		INSN_18373B23E:

		INSN_18373B25E:

		INSN_18373B284:

		INSN_18373B2A4:

		INSN_18373B2C4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kckddchkb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 11) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1837398B6
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local32 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837398B6:

		    if (boolean3 == False)
                goto INSN_183739900
            endif
		    ulong local35 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local35, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local38 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local38, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local41 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local41, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_183739900:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1837399EB
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_1837399EB
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_1837399EB:

		if ( == 0)
            goto INSN_183739AC8
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local60 = 0

		if (int324 <= 0)
            goto INSN_183739AC8
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local60 += 1

		INSN_183739AC8:

		if ( == 0)
            goto INSN_183739B37
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183739B37
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183739B37:

		if ( == 0)
            goto INSN_183739B5C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_183739B5C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_183739B5C:

		if ( == 0)
            goto INSN_183739B71
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_183739B71:

		if ( == 0)
            goto INSN_183739C1F
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_183739BF5
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183739BF5:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_183739C1F:

		if ( == 0)
            goto INSN_183739D47
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_183739C9C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_183739C9C:

		if (boolean14 == False)
            goto INSN_183739CE7
        endif
		ulong local110 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local110, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_183739CE7:

		if (boolean15 == False)
            goto INSN_183739CFC
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183739CFC:

		if (boolean16 == False)
            goto INSN_183739D47
        endif
		ulong local115 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local115, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_183739D47:

		if ( == 0)
            goto INSN_183739E29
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
            goto INSN_183739D9B
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_183739D9B:

		if (boolean14 == False)
            goto INSN_183739DC0
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_183739DC0:

		if (boolean15 == False)
            goto INSN_183739DDA
        endif
		ulong local133 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local133, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_183739DDA:

		if (boolean16 == False)
            goto INSN_183739E1B
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant133

		INSN_183739E1B:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_183739E29:

		if ( == 0)
            goto INSN_183739EA5
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_183739EA5
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183739EA5:

		if ( == 0)
            goto INSN_183739EE8
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_183739EE8
        endif
		ulong local149 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local149, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_183739EE8:
		return


