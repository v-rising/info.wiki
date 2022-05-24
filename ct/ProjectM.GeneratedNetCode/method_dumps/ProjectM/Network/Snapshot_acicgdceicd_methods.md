Type: Snapshot_acicgdceicd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acicgdceicd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local7 = 0
		System.Int32 39 = 39
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 14) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		ulong local29 = 0

		if (item != 0)
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        System.Single bonfire_Strength = this.Bonfire_Strength

		        if (local29 <= bonfire_Strength)

		            if (bonfire_Strength > 1)
		            endif
                    
		            System.Object[] local34 = new System.Object[4]
		            ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		            if (local34 != 0)

		                if (local34 == 0)
                            goto INSN_1848BE1DD
                        endif
		            endif
                    
		            local34[0] = local34
		            System.Single bonfire_Strength2 = this.Bonfire_Strength

		            if (local34 == 0)
                        goto INSN_1848BCECE
                    endif

		            if (local34 == 0)
                        goto INSN_1848BE1FD
                    endif

		            INSN_1848BCECE:
		            local34[1] = local34

		            if (local38 == 0)
                        goto INSN_1848BCF20
                    endif

		            if (local38 == 0)
                        goto INSN_1848BE21D
                    endif

		            INSN_1848BCF20:
		            local34[2] = local38

		            if (local38 == 0)
                        goto INSN_1848BCF72
                    endif

		            if (local38 == 0)
                        goto INSN_1848BE23D
                    endif

		            INSN_1848BCF72:
		            local34[3] = local38

		            System.String string = System.String.Format("Synced Float '(float)Bonfire_Strength' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local34) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1848BCFE2
                endif

		        if (bonfire_Strength <= 1)
                    goto INSN_1848BCFE6
                endif

		        INSN_1848BCFE2:

		        INSN_1848BCFE6:

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1848BCFF9
                endif

		        if (local29 <= 1)
                    goto INSN_1848BCFFC
                endif

		        INSN_1848BCFF9:
		        ulong local46 = 0

		        INSN_1848BCFFC:
		        ulong local48 = 0

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local46, local48, 1, local49) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    endif
            

		    if (item == 0)
                goto INSN_1848BD2B1
            endif
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write()
		    System.Boolean burnContainer_Enabled = this.BurnContainer_Enabled

		    netBuffer.Write(burnContainer_Enabled) //(Boolean value)

		    if (item == 0)
                goto INSN_1848BD2B1
            endif
		    System.Single burnContainer_Progress = this.BurnContainer_Progress

		    if (local29 > burnContainer_Progress)
                goto INSN_1848BD095
            endif

		    if (burnContainer_Progress <= 1)
                goto INSN_1848BD242
            endif

		    INSN_1848BD095:
		    System.Object[] local55 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID

		    if (local55 == 0)
                goto INSN_1848BD0EC
            endif

		    if (local55 == 0)
                goto INSN_1848BE25D
            endif

		    INSN_1848BD0EC:
		    local55[0] = local55
		    System.Single burnContainer_Progress2 = this.BurnContainer_Progress

		    if (local55 == 0)
                goto INSN_1848BD142
            endif

		    if (local55 == 0)
                goto INSN_1848BE283
            endif

		    INSN_1848BD142:
		    local55[1] = local55

		    if (local59 == 0)
                goto INSN_1848BD194
            endif

		    if (local59 == 0)
                goto INSN_1848BE2A3
            endif

		    INSN_1848BD194:
		    local55[2] = local59

		    if (local59 == 0)
                goto INSN_1848BD1E6
            endif

		    if (local59 == 0)
                goto INSN_1848BE2C3
            endif

		    INSN_1848BD1E6:
		    local55[3] = local59

		    System.String string2 = System.String.Format("Synced Float '(float)BurnContainer_Progress' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local55) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single burnContainer_Progress3 = this.BurnContainer_Progress

		    INSN_1848BD242:
		    burnContainer_Progress2 = burnContainer_Progress3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1848BD256
            endif

		    if (burnContainer_Progress3 <= 1)
                goto INSN_1848BD25A
            endif

		    INSN_1848BD256:

		    INSN_1848BD25A:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1848BD26D
            endif

		    if (local29 <= 1)
                goto INSN_1848BD270
            endif

		    INSN_1848BD26D:
		    ulong local67 = 0

		    INSN_1848BD270:
		    ulong local69 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local67, local69, 1, local70) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848BD2B1:

		    if (item == 0)
                goto INSN_1848BD3A0
            endif

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local74 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_1848BD3A0
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean = .TryAdd()
		    local74 += 1

		    System.Int32 length3 = .Length

		    INSN_1848BD3A0:

		    if ( == 0)
                goto INSN_1848BD490
            endif

		    System.Int32 length4 = .Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local86 = 0

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_1848BD490
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local86 += 1

		    System.Int32 length6 = .Length

		    INSN_1848BD490:

		    if ( == 0)
                goto INSN_1848BD505
            endif
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_1848BD505
            endif
		    ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1848BD505:

		    if ( == 0)
                goto INSN_1848BD543
            endif
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_1848BD543
            endif

		    netBuffer.Write(local67) //(Double source)

		    INSN_1848BD543:

		    if ( == 0)
                goto INSN_1848BD55A
            endif
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		    INSN_1848BD55A:

		    if ( == 0)
                goto INSN_1848BD613
            endif
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_1848BD5E3
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_1848BD5E3:
		    System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		    netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		    System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		    netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		    System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		    netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		    INSN_1848BD613:

		    if ( == 0)
                goto INSN_1848BDB5F
            endif
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)
		    System.Boolean health_IsDead = this.Health_IsDead

		    netBuffer.Write(health_IsDead) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_1848BD6D0
            endif
		    System.Single _Value = this.Health_MaxHealth._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1848BD6D0:

		    if (boolean4 == False)
                goto INSN_1848BD911
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local29 > health_MaxRecoveryHealth)
                goto INSN_1848BD6F7
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_1848BD8A2
            endif

		    INSN_1848BD6F7:
		    System.Object[] local133 = new System.Object[4]

		    if (local133 == 0)
                goto INSN_1848BD74C
            endif

		    if (local133 == 0)
                goto INSN_1848BE2E3
            endif

		    INSN_1848BD74C:
		    local133[0] = local133
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    if (local133 == 0)
                goto INSN_1848BD7A2
            endif

		    if (local133 == 0)
                goto INSN_1848BE309
            endif

		    INSN_1848BD7A2:
		    local133[1] = local133

		    if (local137 == 0)
                goto INSN_1848BD7F4
            endif

		    if (local137 == 0)
                goto INSN_1848BE329
            endif

		    INSN_1848BD7F4:
		    local133[2] = local137

		    if (local137 == 0)
                goto INSN_1848BD846
            endif

		    if (local137 == 0)
                goto INSN_1848BE349
            endif

		    INSN_1848BD846:
		    local133[3] = local137

		    System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local133) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		    INSN_1848BD8A2:
		    health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1848BD8B6
            endif

		    if (health_MaxRecoveryHealth3 <= 100000)
                goto INSN_1848BD8BA
            endif

		    INSN_1848BD8B6:

		    INSN_1848BD8BA:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1848BD8CD
            endif

		    if (local29 <= 100000)
                goto INSN_1848BD8D0
            endif

		    INSN_1848BD8CD:

		    INSN_1848BD8D0:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local29, local29, 100000, local146) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848BD911:

		    if (boolean4 == False)
                goto INSN_1848BD927
            endif

		    netBuffer.Write(local29) //(Double source)

		    INSN_1848BD927:

		    if (boolean4 == False)
                goto INSN_1848BDB5F
            endif
		    System.Single health_Value = this.Health_Value

		    if (local29 > health_Value)
                goto INSN_1848BD945
            endif

		    if (health_Value <= 100000)
                goto INSN_1848BDAF0
            endif

		    INSN_1848BD945:
		    System.Object[] local149 = new System.Object[4]

		    if (local149 == 0)
                goto INSN_1848BD99A
            endif

		    if (local149 == 0)
                goto INSN_1848BE369
            endif

		    INSN_1848BD99A:
		    local149[0] = local149
		    System.Single health_Value2 = this.Health_Value

		    if (local149 == 0)
                goto INSN_1848BD9F0
            endif

		    if (local149 == 0)
                goto INSN_1848BE38F
            endif

		    INSN_1848BD9F0:
		    local149[1] = local149

		    if (local153 == 0)
                goto INSN_1848BDA42
            endif

		    if (local153 == 0)
                goto INSN_1848BE3AF
            endif

		    INSN_1848BDA42:
		    local149[2] = local153

		    if (local153 == 0)
                goto INSN_1848BDA94
            endif

		    if (local153 == 0)
                goto INSN_1848BE3CF
            endif

		    INSN_1848BDA94:
		    local149[3] = local153

		    System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local149) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		    System.Single health_Value3 = this.Health_Value

		    INSN_1848BDAF0:
		    health_Value2 = health_Value3

		    [instruction error - managed method being called is null]

		    if (string4 != 0)
                goto INSN_1848BDB04
            endif

		    if (health_Value3 <= 100000)
                goto INSN_1848BDB08
            endif

		    INSN_1848BDB04:

		    INSN_1848BDB08:

		    [instruction error - managed method being called is null]

		    if (string4 != 0)
                goto INSN_1848BDB1B
            endif

		    if (local29 <= 100000)
                goto INSN_1848BDB1E
            endif

		    INSN_1848BDB1B:

		    INSN_1848BDB1E:

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local29, local29, 100000, local162) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1848BDB5F:

		    if ( == 0)
                goto INSN_1848BDB76
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_1848BDB76:

		    if ( == 0)
                goto INSN_1848BDFAC
            endif

		    System.Int32 length7 = netBuffer.Length

		    netBuffer.Write(length7) //(Int32 source)

		    System.Int32 length8 = netBuffer.Length

		    if (length8 <= 0)
                goto INSN_1848BDFAC
            endif

		    T item4 = netBuffer.Item
		      = .

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean5 = .TryAdd()

		    netBuffer.Write()

		    if (constant342 <= 0xFFF)
                goto INSN_1848BDDD7
            endif
		    System.Object[] local173 = new System.Object[4]
		    local173[0] = local173
		    local173[1] = local173
		    local173[2] = local177
		    local173[3] = local179

		    System.String string5 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local173) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string5) //(Object message)

		    INSN_1848BDDD7:
		    ulong local185 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local185, True, True) //(Int32 min, Int32 max, Int32 value)

		    if (boolean4 <= True)
                goto INSN_1848BDF62
            endif
		    System.Object[] local187 = new System.Object[4]
		      = local179.



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acicgdceicd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		if (local6 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.Bonfire_IsActive = boolean2

		    if (boolean != False)
		        ulong local29 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local29, 1, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		        this.Bonfire_Strength = single
		    endif
            

		    if (local6 == 0)
                goto INSN_1848BC377
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.BurnContainer_Enabled = boolean4

		    if (boolean3 == False)
                goto INSN_1848BC377
            endif
		    ulong local36 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local36, 1, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.BurnContainer_Progress = single2

		    INSN_1848BC377:

		    if (local6 == 0)
                goto INSN_1848BC45E
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_CastleBuildingAttachedChildrenBuffer.Clear()
		    ulong local43 = 0

		    if (int32 <= 0)
                goto INSN_1848BC45E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int322 = networkId.Add(networkId) //(T elem)
		    local43 += 1

		    INSN_1848BC45E:

		    if ( == 0)
                goto INSN_1848BC53B
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    int32 = int323

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local55 = 0

		    if (int32 <= 0)
                goto INSN_1848BC53B
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local55 += 1

		    INSN_1848BC53B:

		    if ( == 0)
                goto INSN_1848BC5AA
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1848BC5AA
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848BC5AA:

		    if ( == 0)
                goto INSN_1848BC5CE
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1848BC5CE
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1848BC5CE:

		    if ( == 0)
                goto INSN_1848BC5E2
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean7

		    INSN_1848BC5E2:

		    if ( == 0)
                goto INSN_1848BC690
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean9

		    if (boolean8 == False)
                goto INSN_1848BC666
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848BC666:

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean10

		    System.Boolean boolean11 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean11

		    System.Boolean boolean12 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean12

		    INSN_1848BC690:

		    if ( == 0)
                goto INSN_1848BC7B5
            endif

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    System.Boolean boolean17 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean17

		    if (boolean13 == False)
                goto INSN_1848BC70C
            endif

		    System.Single single3 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single3) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_1848BC70C:

		    if (boolean14 == False)
                goto INSN_1848BC75A
            endif
		    ulong local106 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local106, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single4

		    INSN_1848BC75A:

		    if (boolean15 == False)
                goto INSN_1848BC76F
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_1848BC76F:

		    if (boolean16 == False)
                goto INSN_1848BC7B5
            endif
		    ulong local111 = 0

		    System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local111, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single5

		    INSN_1848BC7B5:

		    if ( == 0)
                goto INSN_1848BC7C9
            endif

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean18

		    INSN_1848BC7C9:

		    if ( == 0)
                goto INSN_1848BC8F5
            endif

		    System.Int32 int325 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local120 = 0

		    if (int325 <= 0)
                goto INSN_1848BC8F5
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int326 = netBuffer.ReadInt32()
		    ulong local129 = 0

		    System.Int32 int327 = netBuffer.ReadRangedInteger(local129, 0xFFF) //(Int32 min, Int32 max)
		    ulong local132 = 0

		    System.Int32 int328 = netBuffer.ReadRangedInteger(local132, 0xFFF) //(Int32 min, Int32 max)

		    System.Int32 int329 = netBuffer.Add(local132) //(T elem)
		    local120 += 1

		    INSN_1848BC8F5:

		    if ( == 0)
                goto INSN_1848BC9D6
            endif

		    System.Boolean boolean19 = netBuffer.ReadBoolean()

		    System.Boolean boolean20 = netBuffer.ReadBoolean()

		    System.Boolean boolean21 = netBuffer.ReadBoolean()

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    if (boolean19 == False)
                goto INSN_1848BC949
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single6

		    INSN_1848BC949:

		    if (boolean20 == False)
                goto INSN_1848BC96E
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single8

		    INSN_1848BC96E:

		    if (boolean21 == False)
                goto INSN_1848BC988
            endif
		    ulong local150 = 0
		    System.Int32 3 = 3

		    System.Int32 int3210 = netBuffer.ReadRangedInteger(local150, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int3210

		    INSN_1848BC988:

		    if (boolean22 == False)
                goto INSN_1848BC9C8
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant141

		    INSN_1848BC9C8:

		    System.Boolean boolean23 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean23

		    INSN_1848BC9D6:

		    if ( == 0)
                goto INSN_1848BCA45
            endif

		    System.Boolean boolean24 = netBuffer.ReadBoolean()

		    if (boolean24 == False)
                goto INSN_1848BCA45
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId6

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1848BCA45:

		    if ( == 0)
                goto INSN_1848BCA70
            endif

		    System.Boolean boolean25 = netBuffer.ReadBoolean()

		    if (boolean25 == False)
                goto INSN_1848BCA70
            endif
		    ulong local166 = 0

		    System.Int32 int3211 = netBuffer.ReadRangedInteger(local166, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int3211

		    INSN_1848BCA70:
		    return


