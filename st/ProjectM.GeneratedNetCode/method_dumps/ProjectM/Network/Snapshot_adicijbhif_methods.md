Type: Snapshot_adicijbhif


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adicijbhif
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 37 = 37
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 12) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18391D4E2
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18391D4E2:

		    if (item == 0)
                goto INSN_18391D8B0
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18391D6A4
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_18391D554
            endif

		    if (local37 == 0)
                goto INSN_18391E3AC
            endif

		    INSN_18391D554:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18391D5A3
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18391E3CC
            endif

		    INSN_18391D5A3:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18391D5F3
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18391E3EC
            endif

		    INSN_18391D5F3:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_18391D644
            endif

		    if (40 == 0)
                goto INSN_18391E40C
            endif

		    INSN_18391D644:
		    local37[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18391D6A4:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_18391D87A
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_18391D72D
            endif

		    if (local48 == 0)
                goto INSN_18391E42C
            endif

		    INSN_18391D72D:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_18391D77C
            endif

		    if (local48 == 0)
                goto INSN_18391E44C
            endif

		    INSN_18391D77C:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_18391D7C9
            endif

		    if (local48 == 0)
                goto INSN_18391E46C
            endif

		    INSN_18391D7C9:
		    local48[2] = local48

		    if (40 == 0)
                goto INSN_18391D81A
            endif

		    if (40 == 0)
                goto INSN_18391E48C
            endif

		    INSN_18391D81A:
		    local48[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_18391D87A:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18391D8B0:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_18391D99F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18391D99F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_18391D99F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local70 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18391DA7F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local70 += 1

		System.Int32 length6 = .Length

		INSN_18391DA7F:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_18391DAF2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_18391DAF2:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18391DB2D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_18391DB2D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18391DBC8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18391DBC8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 25 = 25

		[instruction error - managed method being called is null]
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_18391DCC5
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_18391DCC5:
		ulong local113 = 0

		if (boolean5 == False)
            goto INSN_18391DEFE
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local113 > health_MaxRecoveryHealth)
            goto INSN_18391DCEE
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18391DE91
        endif

		INSN_18391DCEE:
		System.Object[] local115 = new System.Object[4]

		if (local115 == 0)
            goto INSN_18391DD43
        endif

		if (local115 == 0)
            goto INSN_18391E4AC
        endif

		INSN_18391DD43:
		local115[0] = local115

		if (local115 == 0)
            goto INSN_18391DD96
        endif

		if (local115 == 0)
            goto INSN_18391E4D8
        endif

		INSN_18391DD96:
		local115[1] = local115

		if (local115 == 0)
            goto INSN_18391DDE6
        endif

		if (local115 == 0)
            goto INSN_18391E4F8
        endif

		INSN_18391DDE6:
		local115[2] = local115

		if (local115 == 0)
            goto INSN_18391DE36
        endif

		if (local115 == 0)
            goto INSN_18391E518
        endif

		INSN_18391DE36:
		local115[3] = local115

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18391DE91:
		local117 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18391DEA4
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18391DEA7
        endif

		INSN_18391DEA4:

		INSN_18391DEA7:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_18391DEBB
        endif

		if (local113 <= 100000)
            goto INSN_18391DEBE
        endif

		INSN_18391DEBB:
		ulong local124 = 0

		INSN_18391DEBE:
		ulong local126 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local124, local126, 100000, local127) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18391DEFE:

		if (boolean5 == False)
            goto INSN_18391DF13
        endif

		netBuffer.Write(local124) //(Double source)

		INSN_18391DF13:

		if (boolean5 == False)
            goto INSN_18391E140
        endif
		System.Single health_Value = this.Health_Value

		if (local113 > health_Value)
            goto INSN_18391DF30
        endif

		if (health_Value <= 100000)
            goto INSN_18391E0D3
        endif

		INSN_18391DF30:
		System.Object[] local130 = new System.Object[4]

		if (local130 == 0)
            goto INSN_18391DF85
        endif

		if (local130 == 0)
            goto INSN_18391E538
        endif

		INSN_18391DF85:
		local130[0] = local130

		if (local130 == 0)
            goto INSN_18391DFD8
        endif

		if (local130 == 0)
            goto INSN_18391E55E
        endif

		INSN_18391DFD8:
		local130[1] = local130

		if (local130 == 0)
            goto INSN_18391E028
        endif

		if (local130 == 0)
            goto INSN_18391E57E
        endif

		INSN_18391E028:
		local130[2] = local130

		if (local130 == 0)
            goto INSN_18391E078
        endif

		if (local130 == 0)
            goto INSN_18391E59E
        endif

		INSN_18391E078:
		local130[3] = local130

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local130) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_18391E0D3:
		local132 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18391E0E6
        endif

		if (health_Value2 <= 100000)
            goto INSN_18391E0E9
        endif

		INSN_18391E0E6:

		INSN_18391E0E9:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_18391E0FD
        endif

		if (local113 <= 100000)
            goto INSN_18391E100
        endif

		INSN_18391E0FD:
		ulong local139 = 0

		INSN_18391E100:
		ulong local141 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local139, local141, 100000, local142) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18391E140:
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18391E1E8
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18391E1E8:

		if (string4 == 0)
            goto INSN_18391E20D
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_18391E20D:

		if (string4 == 0)
            goto INSN_18391E22E
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18391E22E:

		if (string4 == 0)
            goto INSN_18391E267
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_18391E267:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18391E2E9
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18391E2E9:
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_18391E332
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18391E332:
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(int325) //(Boolean value)

		if (int325 == 0)
            goto INSN_18391E36C
        endif
		System.Byte wallpaper_NotSplit_ActiveIndex = this.Wallpaper_NotSplit_ActiveIndex

		netBuffer.Write(wallpaper_NotSplit_ActiveIndex) //(Byte source)

		INSN_18391E36C:
		return
		throw new System.NullReferenceException()

		INSN_18391E3AC:

		INSN_18391E3CC:

		INSN_18391E3EC:

		INSN_18391E40C:

		INSN_18391E42C:

		INSN_18391E44C:

		INSN_18391E46C:

		INSN_18391E48C:

		INSN_18391E4AC:

		INSN_18391E4D8:

		INSN_18391E4F8:

		INSN_18391E518:

		INSN_18391E538:

		INSN_18391E55E:

		INSN_18391E57E:

		INSN_18391E59E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adicijbhif
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 12) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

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

		if (local5 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_18391CB1B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local33 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_18391CB1B:

		    if (boolean3 == False)
                goto INSN_18391CB65
            endif
		    ulong local36 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local36, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local39 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local39, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local42 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local42, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_18391CB65:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_18391CC5B
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_18391CC5B
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_18391CC5B:

		if ( == 0)
            goto INSN_18391CD38
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local61 = 0

		if (int324 <= 0)
            goto INSN_18391CD38
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local61 += 1

		INSN_18391CD38:

		if ( == 0)
            goto INSN_18391CDA7
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18391CDA7
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18391CDA7:

		if ( == 0)
            goto INSN_18391CDCC
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_18391CDCC
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_18391CDCC:

		if ( == 0)
            goto INSN_18391CDE1
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18391CDE1:

		if ( == 0)
            goto INSN_18391CE8F
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_18391CE65
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18391CE65:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_18391CE8F:

		if ( == 0)
            goto INSN_18391CFB7
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean17

		if (boolean13 == False)
            goto INSN_18391CF0C
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18391CF0C:

		if (boolean14 == False)
            goto INSN_18391CF57
        endif
		ulong local111 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local111, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18391CF57:

		if (boolean15 == False)
            goto INSN_18391CF6C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_18391CF6C:

		if (boolean16 == False)
            goto INSN_18391CFB7
        endif
		ulong local116 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local116, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18391CFB7:

		if ( == 0)
            goto INSN_18391D099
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
            goto INSN_18391D00B
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_18391D00B:

		if (boolean14 == False)
            goto INSN_18391D030
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_18391D030:

		if (boolean15 == False)
            goto INSN_18391D04A
        endif
		ulong local134 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local134, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_18391D04A:

		if (boolean16 == False)
            goto INSN_18391D08B
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant135

		INSN_18391D08B:

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean22

		INSN_18391D099:

		if ( == 0)
            goto INSN_18391D115
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_18391D115
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18391D115:

		if ( == 0)
            goto INSN_18391D158
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		if (boolean24 == False)
            goto INSN_18391D158
        endif
		ulong local150 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local150, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_18391D158:

		if ( == 0)
            goto INSN_18391D17B
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_18391D17B
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.Wallpaper_NotSplit_ActiveIndex = byte2

		INSN_18391D17B:
		return


