Type: Snapshot_acgiefhffcg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgiefhffcg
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
                goto INSN_184F076BB
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F076BB:

		    if (item == 0)
                goto INSN_184F07A89
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184F0787D
            endif
		    System.Object[] local35 = new System.Object[4]

		    if (local35 == 0)
                goto INSN_184F0772D
            endif

		    if (local35 == 0)
                goto INSN_184F07FEE
            endif

		    INSN_184F0772D:
		    local35[0] = local35
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F0777C
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F0800E
            endif

		    INSN_184F0777C:
		    local35[1] = castleAreaConnection_ChunkId2
		    ulong local38 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F077CC
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184F0802E
            endif

		    INSN_184F077CC:
		    local35[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_184F0781D
            endif

		    if (40 == 0)
                goto INSN_184F0804E
            endif

		    INSN_184F0781D:
		    local35[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local35) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184F0787D:
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local44, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184F07A53
            endif
		    System.Object[] local46 = new System.Object[4]

		    if (local46 == 0)
                goto INSN_184F07906
            endif

		    if (local46 == 0)
                goto INSN_184F0806E
            endif

		    INSN_184F07906:
		    local46[0] = local46
		      = this.

		    if (local46 == 0)
                goto INSN_184F07955
            endif

		    if (local46 == 0)
                goto INSN_184F0808E
            endif

		    INSN_184F07955:
		    local46[1] = local46

		    if (local46 == 0)
                goto INSN_184F079A2
            endif

		    if (local46 == 0)
                goto INSN_184F080AE
            endif

		    INSN_184F079A2:
		    local46[2] = local46

		    if (40 == 0)
                goto INSN_184F079F3
            endif

		    if (40 == 0)
                goto INSN_184F080CE
            endif

		    INSN_184F079F3:
		    local46[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local46) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184F07A53:
		    ulong local51 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local51, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184F07A89:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184F07B7F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local60 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184F07B7F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local60 += 1

		System.Int32 length3 = .Length

		INSN_184F07B7F:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local68 = 0

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_184F07C5F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local68 += 1

		System.Int32 length6 = .Length

		INSN_184F07C5F:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184F07CD2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184F07CD2:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184F07D0D
        endif

		netBuffer.Write(boolean4) //(Double source)

		INSN_184F07D0D:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184F07DA8
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184F07DA8:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184F07E7D
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184F07E7D:

		if (boolean5 == False)
            goto INSN_184F07EA2
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184F07EA2:

		if (boolean5 == False)
            goto INSN_184F07EC3
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184F07EC3:

		if (boolean5 == False)
            goto INSN_184F07EFC
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184F07EFC:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184F07F7E
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184F07F7E:
		System.Int32 28 = 28

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean6) //(Boolean value)

		if (boolean6 == False)
            goto INSN_184F07FC7
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184F07FC7:
		return
		throw new System.NullReferenceException()

		INSN_184F07FEE:

		INSN_184F0800E:

		INSN_184F0802E:

		INSN_184F0804E:

		INSN_184F0806E:

		INSN_184F0808E:

		INSN_184F080AE:

		INSN_184F080CE:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acgiefhffcg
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
                goto INSN_184F06E91
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local31 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F06E91:

		    if (boolean3 == False)
                goto INSN_184F06EDB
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

		    INSN_184F06EDB:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184F06FCB
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184F06FCB
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local6 += 1

		INSN_184F06FCB:

		if ( == 0)
            goto INSN_184F070A8
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		int324 = int326

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local59 = 0

		if (int324 <= 0)
            goto INSN_184F070A8
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local59 += 1

		INSN_184F070A8:

		if ( == 0)
            goto INSN_184F07117
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F07117
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F07117:

		if ( == 0)
            goto INSN_184F0713C
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184F0713C
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184F0713C:

		if ( == 0)
            goto INSN_184F07151
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_184F07151:

		if ( == 0)
            goto INSN_184F071FF
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean9

		if (boolean8 == False)
            goto INSN_184F071D5
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F071D5:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean12

		INSN_184F071FF:

		if ( == 0)
            goto INSN_184F072E1
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		if (boolean13 == False)
            goto INSN_184F07253
        endif

		System.Single single = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single

		INSN_184F07253:

		if (boolean14 == False)
            goto INSN_184F07278
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single3

		INSN_184F07278:

		if (boolean15 == False)
            goto INSN_184F07292
        endif
		ulong local109 = 0
		System.Int32 3 = 3

		System.Int32 int328 = netBuffer.ReadRangedInteger(local109, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int328

		INSN_184F07292:

		if (boolean16 == False)
            goto INSN_184F072D3
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant111

		INSN_184F072D3:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_184F072E1:

		if ( == 0)
            goto INSN_184F0735D
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_184F0735D
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F0735D:

		if ( == 0)
            goto INSN_184F073A0
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184F073A0
        endif
		ulong local125 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local125, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int329

		INSN_184F073A0:
		return


