Type: Snapshot_agcdcgkeec


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agcdcgkeec
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>& buffer_QueuedWorkstationCraftAction)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 43 = 43
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local11 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local9 += 1
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local8, local13, 16) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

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
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1850613BC
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1850613BC:

		    if (item == 0)
                goto INSN_18506179A
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18506157F
            endif
		    System.Object[] local43 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local43 == 0)
                goto INSN_18506142C
            endif

		    if (local43 == 0)
                goto INSN_185062A20
            endif

		    INSN_18506142C:
		    local43[0] = local43
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18506147E
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_185062A40
            endif

		    INSN_18506147E:
		    local43[1] = castleAreaConnection_ChunkId2
		    ulong local46 = 0

		    if (local47 == 0)
                goto INSN_1850614D0
            endif

		    if (local47 == 0)
                goto INSN_185062A60
            endif

		    INSN_1850614D0:
		    local43[2] = local47

		    if (local49 == 0)
                goto INSN_185061523
            endif

		    if (local49 == 0)
                goto INSN_185062A80
            endif

		    INSN_185061523:
		    local43[3] = local49

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18506157F:
		    ulong local54 = 0
		    ulong local55 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local55, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_185061761
            endif
		    System.Object[] local57 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local57 == 0)
                goto INSN_18506160E
            endif

		    if (local57 == 0)
                goto INSN_185062AA0
            endif

		    INSN_18506160E:
		    local57[0] = local57
		      = this.

		    if (local57 == 0)
                goto INSN_185061660
            endif

		    if (local57 == 0)
                goto INSN_185062AC0
            endif

		    INSN_185061660:
		    local57[1] = local57

		    if (local59 == 0)
                goto INSN_1850616AF
            endif

		    if (local59 == 0)
                goto INSN_185062AE0
            endif

		    INSN_1850616AF:
		    local57[2] = local59

		    if (local61 == 0)
                goto INSN_185061702
            endif

		    if (local61 == 0)
                goto INSN_185062B00
            endif

		    INSN_185061702:
		    local57[3] = local61

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local57) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_185061761:
		    ulong local65 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local65, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18506179A:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_1850618A0
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local75 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1850618A0
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local75 += 1

		System.Int32 length3 = .Length

		INSN_1850618A0:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local86 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_18506197C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local86 += 1

		System.Int32 length6 = .Length

		INSN_18506197C:

		if ( == 0)
            goto INSN_1850619F0
        endif
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_1850619F0
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1850619F0:

		if ( == 0)
            goto INSN_185061A39
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		ulong local100 = 0

		if (boolean4 == False)
            goto INSN_185061A3B
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_185061A39:

		INSN_185061A3B:

		if ( == 0)
            goto INSN_185061A79
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_185061A79
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_185061A79:

		if ( == 0)
            goto INSN_185061A90
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_185061A90:

		if ( == 0)
            goto INSN_185061B48
        endif
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_185061B18
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_185061B18:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_185061B48:
		ulong local124 = 0

		if ( == 0)
            goto INSN_1850620A1
        endif
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_185061C19
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_185061C19:

		if (boolean5 == False)
            goto INSN_185061E56
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local124 > health_MaxRecoveryHealth)
            goto INSN_185061C3F
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_185061DE9
        endif

		INSN_185061C3F:
		System.Object[] local138 = new System.Object[4]

		if (local138 == 0)
            goto INSN_185061C93
        endif

		if (local138 == 0)
            goto INSN_185062B2C
        endif

		INSN_185061C93:
		local138[0] = local138
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local138 == 0)
            goto INSN_185061CE9
        endif

		if (local138 == 0)
            goto INSN_185062B4C
        endif

		INSN_185061CE9:
		local138[1] = local138

		if (local142 == 0)
            goto INSN_185061D3B
        endif

		if (local142 == 0)
            goto INSN_185062B6C
        endif

		INSN_185061D3B:
		local138[2] = local142

		if (local142 == 0)
            goto INSN_185061D8D
        endif

		if (local142 == 0)
            goto INSN_185062B8C
        endif

		INSN_185061D8D:
		local138[3] = local142

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local138) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_185061DE9:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_185061DFC
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_185061DFF
        endif

		INSN_185061DFC:

		INSN_185061DFF:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_185061E13
        endif

		if (local124 <= 100000)
            goto INSN_185061E16
        endif

		INSN_185061E13:
		ulong local150 = 0

		INSN_185061E16:
		ulong local151 = 0
		ulong local152 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local150, local152, 100000, local153) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_185061E56:

		if (boolean5 == False)
            goto INSN_185061E6E
        endif

		netBuffer.Write(local150) //(Double source)

		INSN_185061E6E:

		if (boolean5 == False)
            goto INSN_1850620A1
        endif
		System.Single health_Value = this.Health_Value

		if (local124 > health_Value)
            goto INSN_185061E8C
        endif

		if (health_Value <= 100000)
            goto INSN_185062036
        endif

		INSN_185061E8C:
		System.Object[] local157 = new System.Object[4]

		if (local157 == 0)
            goto INSN_185061EE0
        endif

		if (local157 == 0)
            goto INSN_185062BB2
        endif

		INSN_185061EE0:
		local157[0] = local157
		System.Single health_Value2 = this.Health_Value

		if (local157 == 0)
            goto INSN_185061F36
        endif

		if (local157 == 0)
            goto INSN_185062BD2
        endif

		INSN_185061F36:
		local157[1] = local157

		if (local161 == 0)
            goto INSN_185061F88
        endif

		if (local161 == 0)
            goto INSN_185062BF2
        endif

		INSN_185061F88:
		local157[2] = local161

		if (local161 == 0)
            goto INSN_185061FDA
        endif

		if (local161 == 0)
            goto INSN_185062C12
        endif

		INSN_185061FDA:
		local157[3] = local161

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local157) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_185062036:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_185062049
        endif

		if (health_Value3 <= 100000)
            goto INSN_18506204C
        endif

		INSN_185062049:

		INSN_18506204C:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_185062060
        endif

		if (local124 <= 100000)
            goto INSN_185062063
        endif

		INSN_185062060:
		ulong local169 = 0

		INSN_185062063:
		ulong local170 = 0
		ulong local171 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local169, local171, 100000, local172) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1850620A1:

		if ( == 0)
            goto INSN_1850620B8
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_1850620B8:

		if ( == 0)
            goto INSN_1850624F1
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_1850624F1
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant357 <= 0xFFF)
            goto INSN_185062315
        endif
		System.Object[] local182 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local182[0] = local182
		local182[1] = local182
		local182[2] = local186
		local182[3] = local188

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local182) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)

		INSN_185062315:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agcdcgkeec
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> buffer_QueuedWorkstationCraftAction)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 16 = 16
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1850606B2
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local38 = 265

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1850606B2:

		    if ( == 0)
                goto INSN_1850606FB
            endif
		    ulong local43 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local43, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local46 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local46, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local49 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local49, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_1850606FB:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_1850607FA
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local56 = 266

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local59 = 0

		if (int324 <= 0)
            goto INSN_1850607FA
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local63 = 266

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local59 += 1

		INSN_1850607FA:

		if ( == 0)
            goto INSN_1850608D7
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local70 = 267

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local73 = 0

		if (int326 <= 0)
            goto INSN_1850608D7
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local77 = 267

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local73 += 1

		INSN_1850608D7:

		if ( == 0)
            goto INSN_185060946
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_185060946
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local85 = 268

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_185060946:

		if ( == 0)
            goto INSN_185060970
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_185060970
        endif
		ulong local92 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local92, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_185060970:

		if ( == 0)
            goto INSN_185060995
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_185060995
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_185060995:

		if ( == 0)
            goto INSN_1850609AA
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_1850609AA:

		if ( == 0)
            goto INSN_185060A58
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_185060A2E
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local106 = 269

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_185060A2E:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_185060A58:

		if ( == 0)
            goto INSN_185060B86
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_185060ADC
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_185060ADC:

		if (boolean15 == False)
            goto INSN_185060B2A
        endif
		System.Int64 local131 = 2
		ulong local133 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local133, 100000, local131) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_185060B2A:

		if (boolean16 == False)
            goto INSN_185060B3F
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_185060B3F:

		if ( == 0)
            goto INSN_185060B86
        endif
		System.Int64 local137 = 2
		ulong local139 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local139, 100000, local137) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_185060B86:

		if ( == 0)
            goto INSN_185060B9B
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean19

		INSN_185060B9B:

		if ( == 0)
            goto INSN_185060CC1
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local146 = 270

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local149 = 0

		if (int329 <= 0)
            goto INSN_185060CC1
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local153 = 270

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local159 = 0
		System.Int64 local160 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local159, local160) //(Int32 min, Int32 max)
		ulong local163 = 0
		System.Int64 local164 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local163, local164) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local163) //(T elem)
		local149 += 1

		INSN_185060CC1:

		if ( == 0)
            goto INSN_185060DA7
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_185060DA7
        endif
		System.Int64 local169 = 2
		ulong local171 = 0

		System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local171, 3600, local169) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local176 = 0
		System.Int32 3 = 3

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local176, 3) //(Int32 min, Int32 max)

		System.Int32 int3217 = networkId6.Add(local176) //(T elem)

		INSN_185060DA7:

		if ( == 0)
            goto INSN_185060E90
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_185060E02
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single5

		INSN_185060E02:

		if (boolean21 == False)
            goto INSN_185060E27
        endif

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		System.Single single7 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		INSN_185060E27:

		if (boolean22 == False)
            goto INSN_185060E41
        endif
		ulong local194 = 0
		System.Int32 3 = 3

		System.Int32 int3218 = netBuffer.ReadRangedInteger(local194, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3218

		INSN_185060E41:

		if ( == 0)
            goto INSN_185060E82
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant138

		INSN_185060E82:

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean24

		INSN_185060E90:

		if ( == 0)
            goto INSN_185060EC1
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_185060EC1
        endif
		ulong local203 = 0
		System.Int32 31 = 31

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local203, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3219

		INSN_185060EC1:

		if ( == 0)
            goto INSN_185060F2F
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean26 == False)
            goto INSN_185060F2F
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7
		System.Int64 local209 = 271

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_185060F2F:

		if ( == 0)
            goto INSN_185060F7A
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_185060F7A
        endif
		ulong local216 = 0
		System.Int64 local217 = 255

		System.Int32 int3220 = netBuffer.ReadRangedInteger(local216, local217) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3220

		INSN_185060F7A:
		return


