Type: Snapshot_kdjgjgjgj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kdjgjgjgj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_BloodHuntBuffer>& buffer_BloodHuntBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 42 = 42
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 15) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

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

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local31 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_BloodHuntBuffer item2 = netBuffer.Item
		        ProjectM.PrefabGUID local35 = item2.BloodHuntTarget

		        netBuffer.Write()

		        netBuffer.Write()
		        local31 += 1

		        System.Int32 length3 = netBuffer.Length
		    endif
            

		    if (item == 0)
                goto INSN_18373D475
            endif
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_18373D052
            endif

		    netBuffer.Write()

		    INSN_18373D052:

		    if (item == 0)
                goto INSN_18373D09F
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18373D09F:

		    if (item == 0)
                goto INSN_18373D466
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18373D25A
            endif
		    System.Object[] local50 = new System.Object[4]

		    if (local50 == 0)
                goto INSN_18373D10D
            endif

		    if (local50 == 0)
                goto INSN_18373DFD3
            endif

		    INSN_18373D10D:
		    local50[0] = local50
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373D15C
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373DFF3
            endif

		    INSN_18373D15C:
		    local50[1] = castleAreaConnection_ChunkId2
		    ulong local53 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373D1AC
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373E013
            endif

		    INSN_18373D1AC:
		    local50[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373D1FF
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18373E033
            endif

		    INSN_18373D1FF:
		    local50[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local50) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18373D25A:
		    ulong local58 = 0
		    ulong local59 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local59, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18373D42F
            endif
		    System.Object[] local61 = new System.Object[4]

		    if (local61 == 0)
                goto INSN_18373D2EA
            endif

		    if (local61 == 0)
                goto INSN_18373E053
            endif

		    INSN_18373D2EA:
		    local61[0] = local61
		      = this.

		    if (local61 == 0)
                goto INSN_18373D339
            endif

		    if (local61 == 0)
                goto INSN_18373E073
            endif

		    INSN_18373D339:
		    local61[1] = local61

		    if (local61 == 0)
                goto INSN_18373D386
            endif

		    if (local61 == 0)
                goto INSN_18373E093
            endif

		    INSN_18373D386:
		    local61[2] = local61

		    if (local61 == 0)
                goto INSN_18373D3D3
            endif

		    if (local61 == 0)
                goto INSN_18373E0B3
            endif

		    INSN_18373D3D3:
		    local61[3] = local61

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local61) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18373D42F:
		    ulong local66 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local66, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18373D466:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)

		    INSN_18373D475:

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local75 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_18373D54F
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local75 += 1

		    System.Int32 length6 = .Length

		    INSN_18373D54F:

		    System.Int32 length7 = .Length

		    netBuffer.Write(length7) //(Int32 source)
		    ulong local83 = 0

		    System.Int32 length8 = netBuffer.Length

		    if (length8 <= 0)
                goto INSN_18373D62F
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item4 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()
		    local83 += 1

		    System.Int32 length9 = .Length

		    INSN_18373D62F:
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length9) //(Boolean value)

		    if (length9 == 0)
                goto INSN_18373D6A3
            endif
		    ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_18373D6A3:
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_18373D6EB
            endif
		    System.Int32 7 = 7

		    System.Int32 int324 = netBuffer.WriteRangedInteger()

		    INSN_18373D6EB:
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int324) //(Boolean value)

		    if (int324 == 0)
                goto INSN_18373D727
            endif

		    netBuffer.Write(int324) //(Double source)

		    INSN_18373D727:
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int324) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (int324 == 0)
                goto INSN_18373D7C3
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_18373D7C3:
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
                goto INSN_18373D8C4
            endif
		    System.Single _Value = this.Health_MaxHealth._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18373D8C4:
		    ulong local132 = 0

		    if (boolean5 == False)
                goto INSN_18373DAFD
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local132 > health_MaxRecoveryHealth)
                goto INSN_18373D8ED
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_18373DA90
            endif

		    INSN_18373D8ED:
		    System.Object[] local134 = new System.Object[4]

		    if (local134 == 0)
                goto INSN_18373D942
            endif

		    if (local134 == 0)
                goto INSN_18373E0D3
            endif

		    INSN_18373D942:
		    local134[0] = local134

		    if (local134 == 0)
                goto INSN_18373D995
            endif

		    if (local134 == 0)
                goto INSN_18373E0FF
            endif

		    INSN_18373D995:
		    local134[1] = local134

		    if (local134 == 0)
                goto INSN_18373D9E5
            endif

		    if (local134 == 0)
                goto INSN_18373E11F
            endif

		    INSN_18373D9E5:
		    local134[2] = local134

		    if (local134 == 0)
                goto INSN_18373DA35
            endif

		    if (local134 == 0)
                goto INSN_18373E13F
            endif

		    INSN_18373DA35:
		    local134[3] = local134

		    System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local134) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_18373DA90:
		    local136 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18373DAA3
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_18373DAA6
            endif

		    INSN_18373DAA3:

		    INSN_18373DAA6:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18373DABA
            endif

		    if (local132 <= 100000)
                goto INSN_18373DABD
            endif

		    INSN_18373DABA:
		    ulong local143 = 0

		    INSN_18373DABD:
		    ulong local145 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local143, local145, 100000, local146) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18373DAFD:

		    if (boolean5 == False)
                goto INSN_18373DB12
            endif

		    netBuffer.Write(local143) //(Double source)

		    INSN_18373DB12:

		    if (boolean5 == False)
                goto INSN_18373DD3F
            endif
		    System.Single health_Value = this.Health_Value

		    if (local132 > health_Value)
                goto INSN_18373DB2F
            endif

		    if (health_Value <= 100000)
                goto INSN_18373DCD2
            endif

		    INSN_18373DB2F:
		    System.Object[] local149 = new System.Object[4]

		    if (local149 == 0)
                goto INSN_18373DB84
            endif

		    if (local149 == 0)
                goto INSN_18373E15F
            endif

		    INSN_18373DB84:
		    local149[0] = local149

		    if (local149 == 0)
                goto INSN_18373DBD7
            endif

		    if (local149 == 0)
                goto INSN_18373E185
            endif

		    INSN_18373DBD7:
		    local149[1] = local149

		    if (local149 == 0)
                goto INSN_18373DC27
            endif

		    if (local149 == 0)
                goto INSN_18373E1A5
            endif

		    INSN_18373DC27:
		    local149[2] = local149

		    if (local149 == 0)
                goto INSN_18373DC77
            endif

		    if (local149 == 0)
                goto INSN_18373E1C5
            endif

		    INSN_18373DC77:
		    local149[3] = local149

		    System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local149) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_18373DCD2:
		    local151 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string4 != 0)
                goto INSN_18373DCE5
            endif

		    if (health_Value2 <= 100000)
                goto INSN_18373DCE8
            endif

		    INSN_18373DCE5:

		    INSN_18373DCE8:

		    [instruction error - managed method being called is null]

		    if (string4 != 0)
                goto INSN_18373DCFC
            endif

		    if (local132 <= 100000)
                goto INSN_18373DCFF
            endif

		    INSN_18373DCFC:
		    ulong local158 = 0

		    INSN_18373DCFF:
		    ulong local160 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local158, local160, 100000, local161) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18373DD3F:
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
                goto INSN_18373DE00
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_18373DE00:

		    if (string4 == 0)
                goto INSN_18373DE25
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_18373DE25:

		    if (string4 == 0)
                goto INSN_18373DE46
            endif
		    System.Int32 3 = 3

		    System.Int32 int325 = netBuffer.WriteRangedInteger()

		    INSN_18373DE46:

		    if (string4 == 0)
                goto INSN_18373DE7F
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_18373DE7F:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int325) //(Boolean value)

		    if (int325 == 0)
                goto INSN_18373DED5
            endif
		    System.Int32 31 = 31

		    System.Int32 int326 = netBuffer.WriteRangedInteger()

		    INSN_18373DED5:
		    System.Int32 40 = 40

		    [instruction error - managed method being called is null]
		    int325 = int326

		    netBuffer.Write(int326) //(Boolean value)

		    if (int325 == 0)
                goto INSN_18373DF49
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean6 = .TryAdd()

		    INSN_18373DF49:
		    System.Int32 41 = 41

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean6) //(Boolean value)

		    if (boolean6 == False)
                goto INSN_18373DF93
            endif

		    System.Int32 int327 = netBuffer.WriteRangedInteger()

		    INSN_18373DF93:

		    INSN_18373DFD3:

		    INSN_18373DFF3:

		    INSN_18373E013:

		    INSN_18373E033:

		    INSN_18373E053:

		    INSN_18373E073:

		    INSN_18373E093:

		    INSN_18373E0B3:

		    INSN_18373E0D3:

		    INSN_18373E0FF:

		    INSN_18373E11F:

		    INSN_18373E13F:

		    INSN_18373E15F:

		    INSN_18373E185:

		    INSN_18373E1A5:

		    INSN_18373E1C5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_kdjgjgjgj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_BloodHuntBuffer> buffer_BloodHuntBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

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

		if (local6 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    buffer_BloodHuntBuffer.Clear()

		    if (int32 > 0)

		        System.Int32 int322 = netBuffer.ReadInt32()
		        ulong local30 = 0

		        System.Boolean boolean = netBuffer.ReadBoolean()

		        System.Int32 int323 = buffer_BloodHuntBuffer.Add(local30) //(T elem)

		        if (int32 == 0)
		        endif
                

		        if (local6 == 0)
                    goto INSN_18373C5D7
                endif

		        System.Boolean boolean2 = netBuffer.ReadBoolean()

		        System.Boolean boolean3 = netBuffer.ReadBoolean()

		        System.Boolean boolean4 = netBuffer.ReadBoolean()

		        if (boolean2 == False)
                    goto INSN_18373C51A
                endif

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte

		        INSN_18373C51A:

		        if (boolean3 == False)
                    goto INSN_18373C57F
                endif

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		        System.Int64 local43 = 794

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()

		        INSN_18373C57F:

		        if (boolean4 == False)
                    goto INSN_18373C5C7
                endif
		        ulong local48 = 0
		        System.Int32 40 = 40

		        System.Int32 int324 = netBuffer.ReadRangedInteger(local48, 40) //(Int32 min, Int32 max)
		        this.CastleAreaConnection_ChunkId = int324
		        ulong local51 = 0
		        System.Int32 40 = 40

		        System.Int32 int325 = netBuffer.ReadRangedInteger(local51, 40) //(Int32 min, Int32 max)
		        this. = int325
		        ulong local54 = 0
		        System.Int32 2 = 2

		        System.Int32 int326 = netBuffer.ReadRangedInteger(local54, 2) //(Int32 min, Int32 max)
		        this.CastleAreaConnection_ChunkId.SceneType = int326

		        INSN_18373C5C7:

		        System.Boolean boolean5 = netBuffer.ReadBoolean()
		        this.CastleAreaConnection_FromChunk = boolean5

		        INSN_18373C5D7:

		        if ( == 0)
                    goto INSN_18373C6B7
                endif

		        System.Int32 int327 = netBuffer.ReadInt32()
		        System.Int64 local61 = 795

		        [instruction error - managed method being called is null]

		        .SetBufferLength()

		        .Clear()
		        ulong local64 = 0

		        if (int327 <= 0)
                    goto INSN_18373C6B7
                endif

		        ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        System.Int64 local68 = 795

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int328 = .Add(networkId2) //(T elem)
		        local64 += 1

		        INSN_18373C6B7:

		        if ( == 0)
                    goto INSN_18373C797
                endif

		        System.Int32 int329 = netBuffer.ReadInt32()
		        System.Int64 local75 = 796

		        [instruction error - managed method being called is null]

		        .SetBufferLength()

		        .Clear()
		        ulong local78 = 0

		        if (int329 <= 0)
                    goto INSN_18373C797
                endif

		        ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        System.Int64 local82 = 796

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int3210 = .Add(networkId3) //(T elem)
		        local78 += 1

		        INSN_18373C797:

		        if ( == 0)
                    goto INSN_18373C805
                endif

		        System.Boolean boolean6 = netBuffer.ReadBoolean()

		        if (boolean6 == False)
                    goto INSN_18373C805
                endif

		        ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.CastleHeartConnection_CastleHeartEntity = networkId4
		        System.Int64 local90 = 797

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()

		        INSN_18373C805:

		        if ( == 0)
                    goto INSN_18373C82E
                endif

		        System.Boolean boolean7 = netBuffer.ReadBoolean()

		        if (boolean7 == False)
                    goto INSN_18373C82E
                endif
		        ulong local97 = 0
		        System.Int32 7 = 7

		        System.Int32 int3211 = netBuffer.ReadRangedInteger(local97, 7) //(Int32 min, Int32 max)
		        this.CastleWorkstation_WorkstationLevel = int3211

		        INSN_18373C82E:

		        if ( == 0)
                    goto INSN_18373C852
                endif

		        System.Boolean boolean8 = netBuffer.ReadBoolean()

		        if (boolean8 == False)
                    goto INSN_18373C852
                endif

		        System.Double double = netBuffer.ReadDouble()

		        INSN_18373C852:

		        if ( == 0)
                    goto INSN_18373C866
                endif

		        System.Boolean boolean9 = netBuffer.ReadBoolean()
		        this.DismantleDestroyData_WasDismantled = boolean9

		        INSN_18373C866:

		        if ( == 0)
                    goto INSN_18373C913
                endif

		        System.Boolean boolean10 = netBuffer.ReadBoolean()

		        System.Boolean boolean11 = netBuffer.ReadBoolean()
		        this.EditableTileModel_CanRepair = boolean11

		        if (boolean10 == False)
                    goto INSN_18373C8E9
                endif

		        ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EditableTileModel_CurrentEditor = networkId5
		        System.Int64 local111 = 798

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()

		        INSN_18373C8E9:

		        System.Boolean boolean12 = netBuffer.ReadBoolean()
		        this.EditableTileModel_IsDismantling = boolean12

		        System.Boolean boolean13 = netBuffer.ReadBoolean()
		        this.EditableTileModel_IsEdited = boolean13

		        System.Boolean boolean14 = netBuffer.ReadBoolean()
		        this.EditableTileModel_IsRepairing = boolean14

		        INSN_18373C913:

		        if ( == 0)
                    goto INSN_18373CA3A
                endif

		        System.Boolean boolean15 = netBuffer.ReadBoolean()

		        System.Boolean boolean16 = netBuffer.ReadBoolean()

		        System.Boolean boolean17 = netBuffer.ReadBoolean()

		        System.Boolean boolean18 = netBuffer.ReadBoolean()

		        System.Boolean boolean19 = netBuffer.ReadBoolean()
		        this.Health_IsDead = boolean19

		        if (boolean15 == False)
                    goto INSN_18373C98E
                endif

		        System.Single single = netBuffer.ReadFloat()

		        ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		        System.UInt16 _Identifier = modifiableFloat._Identifier
		        this.Health_MaxHealth._Identifier = _Identifier

		        INSN_18373C98E:

		        if (boolean16 == False)
                    goto INSN_18373C9D9
                endif
		        System.Int64 local136 = 2
		        ulong local137 = 0

		        System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local137, 100000, local136) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.Health_MaxRecoveryHealth = single2

		        INSN_18373C9D9:

		        if (boolean17 == False)
                    goto INSN_18373C9EE
                endif

		        System.Double double2 = netBuffer.ReadDouble()

		        INSN_18373C9EE:

		        if ( == 0)
                    goto INSN_18373CA3A
                endif
		        System.Int64 local142 = 2
		        ulong local143 = 0

		        System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local143, 100000, local142) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.Health_Value = single3

		        INSN_18373CA3A:

		        if ( == 0)
                    goto INSN_18373CA4E
                endif

		        System.Boolean boolean20 = netBuffer.ReadBoolean()
		        this.InteractedUpon_Interacting = boolean20

		        INSN_18373CA4E:

		        if ( == 0)
                    goto INSN_18373CB2F
                endif

		        System.Boolean boolean21 = netBuffer.ReadBoolean()
		        boolean15 = boolean21

		        System.Boolean boolean22 = netBuffer.ReadBoolean()
		        boolean16 = boolean22

		        System.Boolean boolean23 = netBuffer.ReadBoolean()
		        boolean17 = boolean23

		        System.Boolean boolean24 = netBuffer.ReadBoolean()

		        if (boolean15 == False)
                    goto INSN_18373CAA1
                endif

		        System.Single single4 = netBuffer.ReadFloat()
		        this.StaticTransformCompatible_NonStaticTransform_Height = single4

		        INSN_18373CAA1:

		        if (boolean16 == False)
                    goto INSN_18373CAC6
                endif

		        System.Single single5 = netBuffer.ReadFloat()
		        this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		        System.Single single6 = netBuffer.ReadFloat()
		        this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		        INSN_18373CAC6:

		        if (boolean17 == False)
                    goto INSN_18373CAE0
                endif
		        ulong local163 = 0
		        System.Int32 3 = 3

		        System.Int32 int3212 = netBuffer.ReadRangedInteger(local163, 3) //(Int32 min, Int32 max)
		        this.StaticTransformCompatible_NonStaticTransform_Rotation = int3212

		        INSN_18373CAE0:

		        if ( == 0)
                    goto INSN_18373CB21
                endif

		        ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		        this.StaticTransformCompatible_StaticTransform = constant118

		        INSN_18373CB21:

		        System.Boolean boolean25 = netBuffer.ReadBoolean()
		        this.StaticTransformCompatible_UseStaticTransform = boolean25

		        INSN_18373CB2F:

		        if ( == 0)
                    goto INSN_18373CB60
                endif

		        System.Boolean boolean26 = netBuffer.ReadBoolean()

		        if (boolean26 == False)
                    goto INSN_18373CB60
                endif
		        ulong local172 = 0
		        System.Int32 31 = 31

		        System.Int32 int3213 = netBuffer.ReadRangedInteger(local172, 31) //(Int32 min, Int32 max)
		        this.StationServants_Servants = int3213

		        INSN_18373CB60:

		        if ( == 0)
                    goto INSN_18373CBCE
                endif

		        System.Boolean boolean27 = netBuffer.ReadBoolean()

		        if (boolean27 == False)
                    goto INSN_18373CBCE
                endif

		        ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.Team_Value = networkId6
		        System.Int64 local178 = 799

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()

		        INSN_18373CBCE:

		        if ( == 0)
                    goto INSN_18373CC13
                endif

		        System.Boolean boolean28 = netBuffer.ReadBoolean()

		        if (boolean28 == False)
                    goto INSN_18373CC13
                endif
		        ulong local185 = 0
		        System.Int64 local186 = 255

		        System.Int32 int3214 = netBuffer.ReadRangedInteger(local185, local186) //(Int32 min, Int32 max)
		        this.TileModel_DisabledTileTypes = int3214

		        INSN_18373CC13:
		        return


