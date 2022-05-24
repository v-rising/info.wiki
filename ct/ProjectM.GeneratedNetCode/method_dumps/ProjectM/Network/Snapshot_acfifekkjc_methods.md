Type: Snapshot_acfifekkjc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfifekkjc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ResearchBuffer>& buffer_ResearchBuffer)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 45 = 45
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local11 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local9 += 1
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local8, local13, 17) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184EFDC91
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EFDC91:

		    if (item == 0)
                goto INSN_184EFE06F
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_184EFDE54
            endif
		    System.Object[] local44 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local44 == 0)
                goto INSN_184EFDD01
            endif

		    if (local44 == 0)
                goto INSN_184EFF123
            endif

		    INSN_184EFDD01:
		    local44[0] = local44
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EFDD53
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_184EFF143
            endif

		    INSN_184EFDD53:
		    local44[1] = castleAreaConnection_ChunkId2
		    ulong local47 = 0

		    if (local48 == 0)
                goto INSN_184EFDDA5
            endif

		    if (local48 == 0)
                goto INSN_184EFF163
            endif

		    INSN_184EFDDA5:
		    local44[2] = local48

		    if (local50 == 0)
                goto INSN_184EFDDF8
            endif

		    if (local50 == 0)
                goto INSN_184EFF183
            endif

		    INSN_184EFDDF8:
		    local44[3] = local50

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_184EFDE54:
		    ulong local55 = 0
		    ulong local56 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local56, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184EFE036
            endif
		    System.Object[] local58 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local58 == 0)
                goto INSN_184EFDEE3
            endif

		    if (local58 == 0)
                goto INSN_184EFF1A3
            endif

		    INSN_184EFDEE3:
		    local58[0] = local58
		      = this.

		    if (local58 == 0)
                goto INSN_184EFDF35
            endif

		    if (local58 == 0)
                goto INSN_184EFF1C3
            endif

		    INSN_184EFDF35:
		    local58[1] = local58

		    if (local60 == 0)
                goto INSN_184EFDF84
            endif

		    if (local60 == 0)
                goto INSN_184EFF1E3
            endif

		    INSN_184EFDF84:
		    local58[2] = local60

		    if (local62 == 0)
                goto INSN_184EFDFD7
            endif

		    if (local62 == 0)
                goto INSN_184EFF203
            endif

		    INSN_184EFDFD7:
		    local58[3] = local62

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184EFE036:
		    ulong local66 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local66, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184EFE06F:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184EFE160
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)
		ulong local76 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184EFE160
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local76 += 1

		System.Int32 length3 = .Length

		INSN_184EFE160:

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local88 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_184EFE240
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean3 = .TryAdd()
		local88 += 1

		System.Int32 length6 = .Length

		INSN_184EFE240:

		if ( == 0)
            goto INSN_184EFE2B4
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(length6) //(Boolean value)

		if (length6 == 0)
            goto INSN_184EFE2B4
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184EFE2B4:

		if ( == 0)
            goto INSN_184EFE2FD
        endif
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_184EFE2FD
        endif
		System.Int32 7 = 7

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184EFE2FD:

		if ( == 0)
            goto INSN_184EFE33B
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184EFE33B
        endif

		netBuffer.Write(int324) //(Double source)

		INSN_184EFE33B:

		if ( == 0)
            goto INSN_184EFE352
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184EFE352:

		if ( == 0)
            goto INSN_184EFE40A
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (int324 == 0)
            goto INSN_184EFE3DA
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184EFE3DA:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184EFE40A:

		if ( == 0)
            goto INSN_184EFE96C
        endif
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)

		netBuffer.Write(boolean5) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean5 == False)
            goto INSN_184EFE4E0
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184EFE4E0:
		ulong local140 = 0

		if (boolean5 == False)
            goto INSN_184EFE721
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local140 > health_MaxRecoveryHealth)
            goto INSN_184EFE50A
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184EFE6B4
        endif

		INSN_184EFE50A:
		System.Object[] local142 = new System.Object[4]

		if (local142 == 0)
            goto INSN_184EFE55E
        endif

		if (local142 == 0)
            goto INSN_184EFF223
        endif

		INSN_184EFE55E:
		local142[0] = local142
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local142 == 0)
            goto INSN_184EFE5B4
        endif

		if (local142 == 0)
            goto INSN_184EFF24F
        endif

		INSN_184EFE5B4:
		local142[1] = local142

		if (local146 == 0)
            goto INSN_184EFE606
        endif

		if (local146 == 0)
            goto INSN_184EFF26F
        endif

		INSN_184EFE606:
		local142[2] = local146

		if (local146 == 0)
            goto INSN_184EFE658
        endif

		if (local146 == 0)
            goto INSN_184EFF28F
        endif

		INSN_184EFE658:
		local142[3] = local146

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local142) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184EFE6B4:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EFE6C7
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184EFE6CA
        endif

		INSN_184EFE6C7:

		INSN_184EFE6CA:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184EFE6DE
        endif

		if (local140 <= 100000)
            goto INSN_184EFE6E1
        endif

		INSN_184EFE6DE:
		ulong local154 = 0

		INSN_184EFE6E1:
		ulong local156 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local154, local156, 100000, local157) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EFE721:

		if (boolean5 == False)
            goto INSN_184EFE737
        endif

		netBuffer.Write(local154) //(Double source)

		INSN_184EFE737:

		if (boolean5 == False)
            goto INSN_184EFE96C
        endif
		System.Single health_Value = this.Health_Value

		if (local140 > health_Value)
            goto INSN_184EFE755
        endif

		if (health_Value <= 100000)
            goto INSN_184EFE8FF
        endif

		INSN_184EFE755:
		System.Object[] local160 = new System.Object[4]

		if (local160 == 0)
            goto INSN_184EFE7A9
        endif

		if (local160 == 0)
            goto INSN_184EFF2AF
        endif

		INSN_184EFE7A9:
		local160[0] = local160
		System.Single health_Value2 = this.Health_Value

		if (local160 == 0)
            goto INSN_184EFE7FF
        endif

		if (local160 == 0)
            goto INSN_184EFF2D5
        endif

		INSN_184EFE7FF:
		local160[1] = local160

		if (local164 == 0)
            goto INSN_184EFE851
        endif

		if (local164 == 0)
            goto INSN_184EFF2F5
        endif

		INSN_184EFE851:
		local160[2] = local164

		if (local164 == 0)
            goto INSN_184EFE8A3
        endif

		if (local164 == 0)
            goto INSN_184EFF315
        endif

		INSN_184EFE8A3:
		local160[3] = local164

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local160) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184EFE8FF:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EFE912
        endif

		if (health_Value3 <= 100000)
            goto INSN_184EFE915
        endif

		INSN_184EFE912:

		INSN_184EFE915:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184EFE929
        endif

		if (local140 <= 100000)
            goto INSN_184EFE92C
        endif

		INSN_184EFE929:
		ulong local172 = 0

		INSN_184EFE92C:
		ulong local174 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local172, local174, 100000, local175) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EFE96C:

		if ( == 0)
            goto INSN_184EFE9A9
        endif
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_184EFE9A9
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184EFE9A9:

		if ( == 0)
            goto INSN_184EFE9C0
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184EFE9C0:

		if ( == 0)
            goto INSN_184EFEDEB
        endif

		System.Int32 length7 = netBuffer.Length

		netBuffer.Write(length7) //(Int32 source)

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184EFEDEB
        endif

		T item4 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()

		netBuffer.Write()

		if (constant366 <= 0xFFF)
            goto INSN_184EFEC15
        endif
		System.Object[] local190 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID
		local190[0] = local190
		local190[1] = local190
		local190[2] = local194
		local190[3] = local196

		System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local190) //(String format, Object[] args)

		INSN_184EFEC15:

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		if (boolean5 <= string5)
            goto INSN_184EFED9D
        endif
		System.Object[] local203 = new System.Object[4]
		local203[0] = local203
		local203[1] = local203
		local203[2] = local203
		local203[3] = 0xFFF

		System.String string6 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local203) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)

		if (boolean5 <= 0x1000000)
            goto INSN_184EFED9D
        endif

		INSN_184EFED9D:
		ulong local210 = 0

		System.Int32 int326 = netBuffer.WriteRangedInteger(local210, 0x1000000, 0x1000000) //(Int32 min, Int32 max, Int32 value)
		local196 += 1

		System.Int32 length9 = netBuffer.Length

		INSN_184EFEDEB:

		if ( == 0)
            goto INSN_184EFEE9A
        endif

		System.Int32 length10 = netBuffer.Length

		netBuffer.Write(length10) //(Int32 source)
		ulong local215 = 0

		System.Int32 length11 = netBuffer.Length

		if (length11 <= 0)
            goto INSN_184EFEE9A
        endif

		ProjectM.Network.Snapshot_ResearchBuffer item5 = netBuffer.Item

		netBuffer.Write()
		System.Boolean local220 = item5.IsResearchByStation

		netBuffer.Write(local220) //(Int32 source)
		local215 += 1

		System.Int32 length12 = netBuffer.Length

		INSN_184EFEE9A:

		if ( == 0)
            goto INSN_184EFEFD8
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)

		netBuffer.Write(length12) //(Boolean value)

		if (length12 == 0)
            goto INSN_184EFEF47
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184EFEF47:

		if (length12 == 0)
            goto INSN_184EFEF6E
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_184EFEF6E:

		if (length12 == 0)
            goto INSN_184EFEF8F
        endif
		System.Int32 3 = 3

		System.Int32 int327 = netBuffer.WriteRangedInteger()

		INSN_184EFEF8F:

		if (length12 == 0)
            goto INSN_184EFEFC8
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184EFEFC8:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_184EFEFD8:

		if ( == 0)
            goto INSN_184EFF020
        endif
		System.Int32 42 = 42

		[instruction error - managed method being called is null]

		netBuffer.Write(int327) //(Boolean value)

		if (int327 == 0)
            goto INSN_184EFF020
        endif
		System.Int32 31 = 31

		System.Int32 int328 = netBuffer.WriteRangedInteger()

		INSN_184EFF020:

		if ( == 0)
            goto INSN_184EFF098
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		int327 = int328

		netBuffer.Write(int328) //(Boolean value)

		if (int327 == 0)
            goto INSN_184EFF098
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_184EFF098:

		if ( == 0)
            goto INSN_184EFF0E3
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_184EFF0E3
        endif

		System.Int32 int329 = netBuffer.WriteRangedInteger()

		INSN_184EFF0E3:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfifekkjc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ResearchBuffer> buffer_ResearchBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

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
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
                goto INSN_184EFD00C
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId
		    System.Int64 local39 = 82

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EFD00C:

		    if ( == 0)
                goto INSN_184EFD055
            endif
		    ulong local44 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local44, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local47 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local47, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local50 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local50, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184EFD055:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		else
		endif
        

		if ( == 0)
            goto INSN_184EFD14A
        endif

		System.Int32 int324 = netBuffer.ReadInt32()
		System.Int64 local57 = 83

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		ulong local60 = 0

		if (int324 <= 0)
            goto INSN_184EFD14A
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local64 = 83

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = this.Add(networkId2) //(T elem)
		local60 += 1

		INSN_184EFD14A:

		if ( == 0)
            goto INSN_184EFD227
        endif

		System.Int32 int326 = netBuffer.ReadInt32()
		System.Int64 local71 = 84

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local74 = 0

		if (int326 <= 0)
            goto INSN_184EFD227
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local78 = 84

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int327 = .Add(networkId3) //(T elem)
		local74 += 1

		INSN_184EFD227:

		if ( == 0)
            goto INSN_184EFD295
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184EFD295
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId4
		System.Int64 local86 = 85

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EFD295:

		if ( == 0)
            goto INSN_184EFD2BE
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184EFD2BE
        endif
		ulong local93 = 0
		System.Int32 7 = 7

		System.Int32 int328 = netBuffer.ReadRangedInteger(local93, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int328

		INSN_184EFD2BE:

		if ( == 0)
            goto INSN_184EFD2E2
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_184EFD2E2
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184EFD2E2:

		if ( == 0)
            goto INSN_184EFD2F6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean8

		INSN_184EFD2F6:

		if ( == 0)
            goto INSN_184EFD3A3
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean10

		if (boolean9 == False)
            goto INSN_184EFD379
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId5
		System.Int64 local107 = 86

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EFD379:

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean11

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean12

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean13

		INSN_184EFD3A3:

		if ( == 0)
            goto INSN_184EFD4CA
        endif

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean18

		if (boolean14 == False)
            goto INSN_184EFD41E
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_184EFD41E:

		if (boolean15 == False)
            goto INSN_184EFD469
        endif
		System.Int64 local132 = 2
		ulong local133 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local133, 100000, local132) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184EFD469:

		if (boolean16 == False)
            goto INSN_184EFD47E
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EFD47E:

		if ( == 0)
            goto INSN_184EFD4CA
        endif
		System.Int64 local138 = 2
		ulong local139 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local139, 100000, local138) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_184EFD4CA:

		if ( == 0)
            goto INSN_184EFD4EC
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EFD4EC
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte2

		INSN_184EFD4EC:

		if ( == 0)
            goto INSN_184EFD500
        endif

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean20

		INSN_184EFD500:

		if ( == 0)
            goto INSN_184EFD621
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		System.Int64 local151 = 87

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local154 = 0

		if (int329 <= 0)
            goto INSN_184EFD621
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local158 = 87

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3210 = netBuffer.ReadInt32()
		ulong local164 = 0
		System.Int64 local165 = 0xFFF

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local164, local165) //(Int32 min, Int32 max)
		ulong local168 = 0
		System.Int64 local169 = 0xFFF

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local168, local169) //(Int32 min, Int32 max)

		System.Int32 int3213 = netBuffer.Add(local168) //(T elem)
		local154 += 1

		INSN_184EFD621:

		if ( == 0)
            goto INSN_184EFD683
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		networkId6.Clear()

		if (int3214 <= 0)
            goto INSN_184EFD683
        endif

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		ulong local176 = 0

		System.Int32 int3215 = netBuffer.ReadInt32()

		System.Int32 int3216 = networkId6.Add(local176) //(T elem)

		if (int3214 != 0)
            goto INSN_184EFD650
        endif

		INSN_184EFD683:

		if ( == 0)
            goto INSN_184EFD764
        endif

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean22 == False)
            goto INSN_184EFD6D6
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184EFD6D6:

		if (boolean23 == False)
            goto INSN_184EFD6FB
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184EFD6FB:

		if (boolean24 == False)
            goto INSN_184EFD715
        endif
		ulong local194 = 0
		System.Int32 3 = 3

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local194, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int3217

		INSN_184EFD715:

		if ( == 0)
            goto INSN_184EFD756
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant133

		INSN_184EFD756:

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean26

		INSN_184EFD764:

		if ( == 0)
            goto INSN_184EFD795
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_184EFD795
        endif
		ulong local203 = 0
		System.Int32 31 = 31

		System.Int32 int3218 = netBuffer.ReadRangedInteger(local203, 31) //(Int32 min, Int32 max)
		this.StationServants_Servants = int3218

		INSN_184EFD795:

		if ( == 0)
            goto INSN_184EFD803
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_184EFD803
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7
		System.Int64 local209 = 88

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EFD803:

		if ( == 0)
            goto INSN_184EFD84E
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		if (boolean29 == False)
            goto INSN_184EFD84E
        endif
		ulong local216 = 0
		System.Int64 local217 = 255

		System.Int32 int3219 = netBuffer.ReadRangedInteger(local216, local217) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3219

		INSN_184EFD84E:
		return


