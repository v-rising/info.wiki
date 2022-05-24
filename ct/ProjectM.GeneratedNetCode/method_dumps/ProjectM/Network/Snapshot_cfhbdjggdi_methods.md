Type: Snapshot_cfhbdjggdi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfhbdjggdi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 41 = 41
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184337795
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184337795:

		    if (item == 0)
                goto INSN_184337B64
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18433794E
            endif
		    System.Object[] local37 = new System.Object[4]

		    if (local37 == 0)
                goto INSN_184337803
            endif

		    if (local37 == 0)
                goto INSN_1843385B5
            endif

		    INSN_184337803:
		    local37[0] = local37
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184337852
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1843385D5
            endif

		    INSN_184337852:
		    local37[1] = castleAreaConnection_ChunkId2
		    ulong local40 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1843378A2
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1843385F5
            endif

		    INSN_1843378A2:
		    local37[2] = castleAreaConnection_ChunkId2

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_1843378F3
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184338615
            endif

		    INSN_1843378F3:
		    local37[3] = castleAreaConnection_ChunkId2

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18433794E:
		    ulong local45 = 0
		    ulong local46 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local46, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184337B2A
            endif
		    System.Object[] local48 = new System.Object[4]

		    if (local48 == 0)
                goto INSN_1843379DE
            endif

		    if (local48 == 0)
                goto INSN_184338635
            endif

		    INSN_1843379DE:
		    local48[0] = local48
		      = this.

		    if (local48 == 0)
                goto INSN_184337A2D
            endif

		    if (local48 == 0)
                goto INSN_184338655
            endif

		    INSN_184337A2D:
		    local48[1] = local48

		    if (local48 == 0)
                goto INSN_184337A7A
            endif

		    if (local48 == 0)
                goto INSN_184338675
            endif

		    INSN_184337A7A:
		    local48[2] = local48

		    if (local48 == 0)
                goto INSN_184337ACB
            endif

		    if (local48 == 0)
                goto INSN_184338695
            endif

		    INSN_184337ACB:
		    local48[3] = local48

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local48) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184337B2A:
		    ulong local53 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184337B64:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184337C4F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local62 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184337C4F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local62 += 1

		System.Int32 length3 = .Length

		INSN_184337C4F:
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184337CC2
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184337CC2:
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184337CFD
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_184337CFD:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Boolean door_OpenLeftDoor = this.Door_OpenLeftDoor

		netBuffer.Write(door_OpenLeftDoor) //(Boolean value)
		System.Boolean door_OpenState = this.Door_OpenState

		netBuffer.Write(door_OpenState) //(Boolean value)
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184337DBC
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184337DBC:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]
		System.Int32 31 = 31

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)

		netBuffer.Write(boolean4) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184337EB9
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184337EB9:
		ulong local109 = 0

		if (boolean4 == False)
            goto INSN_1843380F2
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local109 > health_MaxRecoveryHealth)
            goto INSN_184337EE2
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184338085
        endif

		INSN_184337EE2:
		System.Object[] local111 = new System.Object[4]

		if (local111 == 0)
            goto INSN_184337F37
        endif

		if (local111 == 0)
            goto INSN_1843386B5
        endif

		INSN_184337F37:
		local111[0] = local111

		if (local111 == 0)
            goto INSN_184337F8A
        endif

		if (local111 == 0)
            goto INSN_1843386E1
        endif

		INSN_184337F8A:
		local111[1] = local111

		if (local111 == 0)
            goto INSN_184337FDA
        endif

		if (local111 == 0)
            goto INSN_184338701
        endif

		INSN_184337FDA:
		local111[2] = local111

		if (local111 == 0)
            goto INSN_18433802A
        endif

		if (local111 == 0)
            goto INSN_184338721
        endif

		INSN_18433802A:
		local111[3] = local111

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local111) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184338085:
		local113 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184338098
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_18433809B
        endif

		INSN_184338098:

		INSN_18433809B:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_1843380AF
        endif

		if (local109 <= 100000)
            goto INSN_1843380B2
        endif

		INSN_1843380AF:
		ulong local120 = 0

		INSN_1843380B2:
		ulong local122 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local120, local122, 100000, local123) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1843380F2:

		if (boolean4 == False)
            goto INSN_184338107
        endif

		netBuffer.Write(local120) //(Double source)

		INSN_184338107:

		if (boolean4 == False)
            goto INSN_184338334
        endif
		System.Single health_Value = this.Health_Value

		if (local109 > health_Value)
            goto INSN_184338124
        endif

		if (health_Value <= 100000)
            goto INSN_1843382C7
        endif

		INSN_184338124:
		System.Object[] local126 = new System.Object[4]

		if (local126 == 0)
            goto INSN_184338179
        endif

		if (local126 == 0)
            goto INSN_184338741
        endif

		INSN_184338179:
		local126[0] = local126

		if (local126 == 0)
            goto INSN_1843381CC
        endif

		if (local126 == 0)
            goto INSN_184338767
        endif

		INSN_1843381CC:
		local126[1] = local126

		if (local126 == 0)
            goto INSN_18433821C
        endif

		if (local126 == 0)
            goto INSN_184338787
        endif

		INSN_18433821C:
		local126[2] = local126

		if (local126 == 0)
            goto INSN_18433826C
        endif

		if (local126 == 0)
            goto INSN_1843387A7
        endif

		INSN_18433826C:
		local126[3] = local126

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local126) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1843382C7:
		local128 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1843382DA
        endif

		if (health_Value2 <= 100000)
            goto INSN_1843382DD
        endif

		INSN_1843382DA:

		INSN_1843382DD:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1843382F1
        endif

		if (local109 <= 100000)
            goto INSN_1843382F4
        endif

		INSN_1843382F1:
		ulong local135 = 0

		INSN_1843382F4:
		ulong local137 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local135, local137, 100000, local138) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184338334:
		System.Int32 32 = 32

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_18433836E
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_18433836E:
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
            goto INSN_18433842B
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_18433842B:

		if (string4 == 0)
            goto INSN_184338450
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184338450:

		if (string4 == 0)
            goto INSN_184338471
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184338471:

		if (string4 == 0)
            goto INSN_1843384AA
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1843384AA:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 39 = 39

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_18433852C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18433852C:
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184338575
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184338575:
		return
		throw new System.NullReferenceException()

		INSN_1843385B5:

		INSN_1843385D5:

		INSN_1843385F5:

		INSN_184338615:

		INSN_184338635:

		INSN_184338655:

		INSN_184338675:

		INSN_184338695:

		INSN_1843386B5:

		INSN_1843386E1:

		INSN_184338701:

		INSN_184338721:

		INSN_184338741:

		INSN_184338767:

		INSN_184338787:

		INSN_1843387A7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfhbdjggdi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)

		if (constant1 == 0)
		endif
        
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 13) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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

		if (local4 == 0)
            goto INSN_184336EF8
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_184336E3C
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.CastleAreaConnection_CastleAreaIndex = byte

		INSN_184336E3C:

		if (boolean2 == False)
            goto INSN_184336EA4
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		[instruction error - managed method being called is null]
		ulong local33 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_184336EA4:
		ulong local34 = 0

		if (boolean3 == False)
            goto INSN_184336EEA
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

		INSN_184336EEA:

		System.Boolean boolean4 = netBuffer.ReadBoolean()
		this.CastleAreaConnection_FromChunk = boolean4

		INSN_184336EF8:

		if (local4 == 0)
            goto INSN_184336FCC
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()

		if (int324 <= 0)
            goto INSN_184336FCC
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local34 += 1

		INSN_184336FCC:

		if ( == 0)
            goto INSN_184337040
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184337040
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local62 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_184337040:
		ulong local63 = 0

		if ( == 0)
            goto INSN_184337068
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184337068
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184337068:

		if ( == 0)
            goto INSN_18433707D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18433707D:

		if ( == 0)
            goto INSN_1843370A0
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.Door_OpenLeftDoor = boolean8

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		this.Door_OpenState = boolean9

		INSN_1843370A0:

		if ( == 0)
            goto INSN_18433714B
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean11

		if (boolean10 == False)
            goto INSN_184337121
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184337121:

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean14

		INSN_18433714B:

		if ( == 0)
            goto INSN_18433726B
        endif

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean19

		if (boolean15 == False)
            goto INSN_1843371C8
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_1843371C8:

		if (boolean16 == False)
            goto INSN_18433720F
        endif
		ulong local103 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local103, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_18433720F:

		if (boolean17 == False)
            goto INSN_184337224
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184337224:

		if (boolean18 == False)
            goto INSN_18433726B
        endif
		ulong local107 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local107, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_18433726B:

		if ( == 0)
            goto INSN_18433728E
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		if (boolean20 == False)
            goto INSN_18433728E
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_18433728E:

		if ( == 0)
            goto INSN_1843372A3
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean21

		INSN_1843372A3:

		if ( == 0)
            goto INSN_184337385
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		boolean15 = boolean22

		System.Boolean boolean23 = netBuffer.ReadBoolean()
		boolean16 = boolean23

		System.Boolean boolean24 = netBuffer.ReadBoolean()
		boolean17 = boolean24

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean18 = boolean25

		if (boolean15 == False)
            goto INSN_1843372F7
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_1843372F7:

		if (boolean16 == False)
            goto INSN_18433731C
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_18433731C:

		if (boolean17 == False)
            goto INSN_184337336
        endif
		ulong local130 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local130, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_184337336:

		if (boolean18 == False)
            goto INSN_184337377
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant128

		INSN_184337377:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_184337385:

		if ( == 0)
            goto INSN_1843373FE
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1843373FE
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1843373FE:

		if ( == 0)
            goto INSN_184337441
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184337441
        endif
		ulong local145 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local145, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_184337441:
		return


