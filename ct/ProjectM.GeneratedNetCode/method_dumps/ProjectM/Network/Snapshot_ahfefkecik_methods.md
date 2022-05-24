Type: Snapshot_ahfefkecik


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ahfefkecik
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_Restricted_InventoryBuffer>& buffer_Restricted_InventoryBuffer)
		ulong local8 = 0
		System.Int32 63 = 63
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local9 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local11 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local9 += 1
		ulong local13 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local8, local13, 20) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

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
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local39 = 0

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = .Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local39 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = .Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local51 = 0

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_184D576A7
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = .Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local51 += 1

		    System.Int32 length6 = .Length

		    INSN_184D576A7:

		    if ( == 0)
                goto INSN_184D5771A
            endif
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_184D5771A
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184D5771A:

		    if ( == 0)
                goto INSN_184D57790
            endif
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_184D5777B
            endif

		    netBuffer.Write(boolean3) //(Double source)

		    INSN_184D5777B:

		    if (boolean3 == False)
                goto INSN_184D57790
            endif

		    netBuffer.Write(boolean3) //(Double source)

		    INSN_184D57790:

		    if ( == 0)
                goto INSN_184D57805
            endif
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_184D57805
            endif
		    ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_184D57805:

		    if ( == 0)
                goto INSN_184D5787A
            endif
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_184D5787A
            endif
		    ProjectM.Network.NetworkId castleRoomConnection_RoomEntity = this.CastleRoomConnection_RoomEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleRoomConnection_RoomEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_184D5787A:

		    if ( == 0)
                goto INSN_184D578C3
            endif
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_184D578C3
            endif
		    System.Int32 7 = 7

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184D578C3:

		    if ( == 0)
                goto INSN_184D57900
            endif
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_184D57900
            endif

		    netBuffer.Write(int32) //(Double source)

		    INSN_184D57900:

		    if ( == 0)
                goto INSN_184D57916
            endif
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		    INSN_184D57916:

		    if ( == 0)
                goto INSN_184D579CB
            endif
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (int32 == 0)
                goto INSN_184D5799E
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean6 = .TryAdd()

		    INSN_184D5799E:
		    System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		    netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		    System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		    netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		    System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		    netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		    INSN_184D579CB:

		    if ( == 0)
                goto INSN_184D57F33
            endif
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]
		    boolean3 = boolean6
		    System.Int32 36 = 36

		    [instruction error - managed method being called is null]
		    System.Int32 37 = 37

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean6) //(Boolean value)
		    boolean6 = boolean3

		    netBuffer.Write(boolean6) //(Boolean value)

		    netBuffer.Write(boolean6) //(Boolean value)

		    netBuffer.Write(boolean6) //(Boolean value)
		    System.Boolean health_IsDead = this.Health_IsDead

		    netBuffer.Write(health_IsDead) //(Boolean value)

		    if (boolean6 == False)
                goto INSN_184D57AA0
            endif
		    System.Single _Value = this.Health_MaxHealth._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184D57AA0:
		    ulong local119 = 0

		    if (boolean3 == False)
                goto INSN_184D57CE5
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local119 > health_MaxRecoveryHealth)
                goto INSN_184D57AC9
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_184D57C78
            endif

		    INSN_184D57AC9:
		    System.Object[] local121 = new System.Object[4]

		    if (local121 == 0)
                goto INSN_184D57B24
            endif

		    if (local121 == 0)
                goto INSN_184D58AF2
            endif

		    INSN_184D57B24:
		    local121[0] = local121
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    if (local121 == 0)
                goto INSN_184D57B79
            endif

		    if (local121 == 0)
                goto INSN_184D58B12
            endif

		    INSN_184D57B79:
		    local121[1] = local121

		    if (local125 == 0)
                goto INSN_184D57BCB
            endif

		    if (local125 == 0)
                goto INSN_184D58B32
            endif

		    INSN_184D57BCB:
		    local121[2] = local125

		    if (local125 == 0)
                goto INSN_184D57C1D
            endif

		    if (local125 == 0)
                goto INSN_184D58B52
            endif

		    INSN_184D57C1D:
		    local121[3] = local125

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local121) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		    INSN_184D57C78:
		    health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D57C8B
            endif

		    if (health_MaxRecoveryHealth3 <= 100000)
                goto INSN_184D57C8E
            endif

		    INSN_184D57C8B:

		    INSN_184D57C8E:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D57CA2
            endif

		    if (local119 <= 100000)
                goto INSN_184D57CA5
            endif

		    INSN_184D57CA2:
		    ulong local133 = 0

		    INSN_184D57CA5:
		    ulong local135 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local133, local135, 100000, local136) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D57CE5:

		    if (boolean6 == False)
                goto INSN_184D57CFA
            endif

		    netBuffer.Write(local133) //(Double source)

		    INSN_184D57CFA:

		    if (boolean6 == False)
                goto INSN_184D57F33
            endif
		    System.Single health_Value = this.Health_Value

		    if (local119 > health_Value)
                goto INSN_184D57D17
            endif

		    if (health_Value <= 100000)
                goto INSN_184D57EC6
            endif

		    INSN_184D57D17:
		    System.Object[] local139 = new System.Object[4]

		    if (local139 == 0)
                goto INSN_184D57D72
            endif

		    if (local139 == 0)
                goto INSN_184D58B72
            endif

		    INSN_184D57D72:
		    local139[0] = local139
		    System.Single health_Value2 = this.Health_Value

		    if (local139 == 0)
                goto INSN_184D57DC7
            endif

		    if (local139 == 0)
                goto INSN_184D58B98
            endif

		    INSN_184D57DC7:
		    local139[1] = local139

		    if (local143 == 0)
                goto INSN_184D57E19
            endif

		    if (local143 == 0)
                goto INSN_184D58BB8
            endif

		    INSN_184D57E19:
		    local139[2] = local143

		    if (local143 == 0)
                goto INSN_184D57E6B
            endif

		    if (local143 == 0)
                goto INSN_184D58BD8
            endif

		    INSN_184D57E6B:
		    local139[3] = local143

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local139) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value3 = this.Health_Value

		    INSN_184D57EC6:
		    health_Value2 = health_Value3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D57ED9
            endif

		    if (health_Value3 <= 100000)
                goto INSN_184D57EDC
            endif

		    INSN_184D57ED9:

		    INSN_184D57EDC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184D57EF0
            endif

		    if (local119 <= 100000)
                goto INSN_184D57EF3
            endif

		    INSN_184D57EF0:
		    ulong local151 = 0

		    INSN_184D57EF3:
		    ulong local153 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local151, local153, 100000, local154) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D57F33:

		    if ( == 0)
                goto INSN_184D57F49
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_184D57F49:

		    if ( == 0)
                goto INSN_184D58386
            endif

		    System.Int32 length7 = netBuffer.Length

		    netBuffer.Write(length7) //(Int32 source)

		    System.Int32 length8 = netBuffer.Length

		    if (length8 <= 0)
                goto INSN_184D58386
            endif

		    T item4 = netBuffer.Item
		      = .

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean7 = .TryAdd()

		    netBuffer.Write()

		    if (constant288 <= 0xFFF)
                goto INSN_184D581AA
            endif
		    System.Object[] local165 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID
		    local165[0] = local165
		    local165[1] = local165
		    local165[2] = local169
		    local165[3] = local170

		    System.String string3 = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local165) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)

		    INSN_184D581AA:
		    ulong local176 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local176, True, True) //(Int32 min, Int32 max, Int32 value)

		    if (boolean6 <= True)
                goto INSN_184D58335
            endif
		    System.Object[] local178 = new System.Object[4]
		    local178[0] = local178
		    local178[1] = local178
		    local178[2] = local178
		    local178[3] = 0xFFF

		    System.String string4 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local178) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string4) //(Object message)

		    if (boolean6 <= 0x1000000)
                goto INSN_184D58335
            endif

		    INSN_184D58335:
		    ulong local185 = 0

		    System.Int32 int323 = netBuffer.WriteRangedInteger(local185, 0x1000000, 0x1000000) //(Int32 min, Int32 max, Int32 value)
		    local170 += 1

		    System.Int32 length9 = netBuffer.Length

		    INSN_184D58386:

		    if ( == 0)
                goto INSN_184D58713
            endif
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]
		    System.Int32 40 = 40

		    [instruction error - managed method being called is null]
		    System.Int32 41 = 41

		    [instruction error - managed method being called is null]
		    System.Int32 42 = 42

		    [instruction error - managed method being called is null]
		    System.Int32 43 = 43

		    [instruction error - managed method being called is null]
		    System.Int32 44 = 44

		    [instruction error - managed method being called is null]
		    System.Int32 45 = 45

		    [instruction error - managed method being called is null]
		    System.Int32 46 = 46

		    [instruction error - managed method being called is null]
		    System.Int32 47 = 47

		    [instruction error - managed method being called is null]
		    System.Int32 48 = 48

		    [instruction error - managed method being called is null]
		    System.Int32 49 = 49

		    [instruction error - managed method being called is null]
		    System.Int32 50 = 50

		    [instruction error - managed method being called is null]
		    System.Int32 51 = 51

		    [instruction error - managed method being called is null]
		    System.Int32 52 = 52

		    [instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ahfefkecik
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_Restricted_InventoryBuffer> buffer_Restricted_InventoryBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 20 = 20
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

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
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()
		    System.Int64 local35 = 300

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		    if (int32 > 0)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        System.Int64 local40 = 300

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int322 = networkId.Add(networkId) //(T elem)
		        local8 += 1
		    endif
            

		    if ( == 0)
                goto INSN_184D5673B
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    System.Int64 local48 = 301

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_184D5673B
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    System.Int64 local53 = 301

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local8 += 1

		    INSN_184D5673B:

		    if ( == 0)
                goto INSN_184D567AA
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_184D567AA
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleFloorRoof_RoofEntity = networkId3
		    System.Int64 local61 = 302

		    [instruction error - managed method being called is null]
		    ulong local64 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D567AA:
		    ulong local65 = 0

		    if ( == 0)
                goto INSN_184D567F6
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184D567E1
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184D567E1:

		    if (boolean3 == False)
                goto INSN_184D567F6
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_184D567F6:

		    if ( == 0)
                goto INSN_184D56862
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184D56862
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId4
		    System.Int64 local78 = 303

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D56862:

		    if ( == 0)
                goto INSN_184D568CE
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184D568CE
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleRoomConnection_RoomEntity = networkId5
		    System.Int64 local85 = 304

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D568CE:

		    if ( == 0)
                goto INSN_184D568F8
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184D568F8
            endif
		    ulong local91 = 0
		    System.Int32 7 = 7

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local91, 7) //(Int32 min, Int32 max)
		    this.CastleWorkstation_WorkstationLevel = int325

		    INSN_184D568F8:

		    if ( == 0)
                goto INSN_184D5691D
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_184D5691D
            endif

		    System.Double double3 = netBuffer.ReadDouble()

		    INSN_184D5691D:

		    if ( == 0)
                goto INSN_184D56932
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean8

		    INSN_184D56932:

		    if ( == 0)
                goto INSN_184D569DD
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean10

		    if (boolean9 == False)
                goto INSN_184D569B3
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId6
		    System.Int64 local105 = 305

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D569B3:

		    System.Boolean boolean11 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean11

		    System.Boolean boolean12 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean12

		    System.Boolean boolean13 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean13

		    INSN_184D569DD:

		    if ( == 0)
                goto INSN_184D56B13
            endif

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    System.Boolean boolean17 = netBuffer.ReadBoolean()

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean18

		    if (boolean14 == False)
                goto INSN_184D56A62
            endif

		    System.Single single = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_184D56A62:

		    if (boolean15 == False)
                goto INSN_184D56AB0
            endif
		    System.Int64 local129 = 2
		    ulong local131 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local131, 100000, local129) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_184D56AB0:

		    if (boolean16 == False)
                goto INSN_184D56AC5
            endif

		    System.Double double4 = netBuffer.ReadDouble()

		    INSN_184D56AC5:

		    if (boolean17 == False)
                goto INSN_184D56B0B
            endif
		    System.Int64 local135 = 2
		    ulong local137 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local137, 100000, local135) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_184D56B0B:

		    INSN_184D56B13:

		    if ( == 0)
                goto INSN_184D56B28
            endif

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean19

		    INSN_184D56B28:

		    if ( == 0)
                goto INSN_184D56C55
            endif

		    System.Int32 int326 = netBuffer.ReadInt32()
		    System.Int64 local144 = 306

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local147 = 0

		    if (int326 <= 0)
                goto INSN_184D56C55
            endif

		    ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    System.Int64 local151 = 306

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int327 = netBuffer.ReadInt32()
		    ulong local157 = 0
		    System.Int64 local158 = 0xFFF

		    System.Int32 int328 = netBuffer.ReadRangedInteger(local157, local158) //(Int32 min, Int32 max)
		    ulong local161 = 0
		    System.Int64 local162 = 0xFFF

		    System.Int32 int329 = netBuffer.ReadRangedInteger(local161, local162) //(Int32 min, Int32 max)

		    System.Int32 int3210 = netBuffer.Add(local161) //(T elem)
		    local147 += 1

		    INSN_184D56C55:

		    if ( == 0)
                goto INSN_184D56E79
            endif

		    System.Boolean boolean20 = netBuffer.ReadBoolean()

		    System.Boolean boolean21 = netBuffer.ReadBoolean()

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    System.Boolean boolean23 = netBuffer.ReadBoolean()

		    System.Boolean boolean24 = netBuffer.ReadBoolean()

		    System.Boolean boolean25 = netBuffer.ReadBoolean()

		    System.Boolean boolean26 = netBuffer.ReadBoolean()

		    System.Boolean boolean27 = netBuffer.ReadBoolean()

		    System.Boolean boolean28 = netBuffer.ReadBoolean()

		    System.Boolean boolean29 = netBuffer.ReadBoolean()

		    System.Boolean boolean30 = netBuffer.ReadBoolean()

		    System.Boolean boolean31 = netBuffer.ReadBoolean()

		    System.Boolean boolean32 = netBuffer.ReadBoolean()

		    System.Boolean boolean33 = netBuffer.ReadBoolean()

		    System.Boolean boolean34 = netBuffer.ReadBoolean()

		    if (boolean20 == False)
                goto INSN_184D56D3F
            endif

		    System.Int32 int3211 = netBuffer.ReadInt32()
		    this.Pylonstation_BurnRate = int3211

		    INSN_184D56D3F:

		    if (boolean21 == False)
                goto INSN_184D56D52
            endif

		    System.Int32 int3212 = netBuffer.ReadInt32()
		    this.Pylonstation_CurrentRecipeGuid = int3212

		    INSN_184D56D52:

		    if (boolean22 == False)
                goto INSN_184D56D65
            endif

		    System.Int32 int3213 = netBuffer.ReadInt32()
		    this.Pylonstation_FloorCount = int3213

		    INSN_184D56D65:

		    if (boolean23 == False)
                goto INSN_184D56D78
            endif

		    System.Int32 int3214 = netBuffer.ReadInt32()
		    this.Pylonstation_FuelAmount = int3214

		    INSN_184D56D78:

		    if ( == 0)
                goto INSN_184D56D8E
            endif

		    System.Single single4 = netBuffer.ReadFloat()
		    this.Pylonstation_FuelPercentage = single4

		    INSN_184D56D8E:

		    if ( == 0)
                goto INSN_184D56DA2
            endif

		    System.Int32 int3215 = netBuffer.ReadInt32()
		    this.Pylonstation_Level = int3215

		    INSN_184D56DA2:

		    if ( == 0)
                goto INSN_184D56DB7
            endif

		    System.Int32 int3216 = netBuffer.ReadInt32()
		    this.Pylonstation_MinutesRemaining = int3216

		    INSN_184D56DB7:

		    if ( == 0)
                goto INSN_184D56DCC
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.Pylonstation_NestCount = byte

		    INSN_184D56DCC:

		    if ( == 0)
                goto INSN_184D56DE3
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.Pylonstation_Progress = single5

		    INSN_184D56DE3:

		    if ( == 0)
                goto INSN_184D56DF8
            endif

		    System.Int32 int3217 = netBuffer.ReadInt32()
		    this.Pylonstation_PylonCount = int3217

		    INSN_184D56DF8:

		    if ( == 0)
                goto INSN_184D56E10
            endif

		    System.Byte byte2 = netBuffer.ReadByte()
		    this.Pylonstation_SafetyBoxCount = byte2

		    INSN_184D56E10:

		    if ( == 0)
                goto INSN_184D56E28
            endif

		    System.Int32 int3218 = netBuffer.ReadInt32()
		    this.Pylonstation_ServantCount = int3218

		    INSN_184D56E28:

		    if ( == 0)
                goto INSN_184D56E42
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Pylonstation_SpeedModifier = single6

		    INSN_184D56E42:

		    if ( == 0)
                goto INSN_184D56E61
            endif
		    ulong local222 = 0
		    System.Int32 3 = 3

		    System.Int32 int3219 = netBuffer.ReadRangedInteger(local222, 3) //(Int32 min, Int32 max)
		    this.Pylonstation_State = int3219

		    INSN_184D56E61:

		    if ( == 0)
                goto INSN_184D56E79
            endif

		    System.Byte byte3 = netBuffer.ReadByte()
		    this.Pylonstation_TombCount = byte3

		    INSN_184D56E79:

		    if ( == 0)
                goto INSN_184D56EDF
            endif

		    System.Int32 int3220 = netBuffer.ReadInt32()

		    boolean21.Clear()

		    if (int3220 <= 0)
                goto INSN_184D56EDF
            endif

		    System.UInt64 uInt64 = netBuffer.ReadUInt64()
		    ulong local230 = 0

		    System.Int32 int3221 = netBuffer.ReadInt32()

		    System.Int32 int3222 = boolean21.Add(local230) //(T elem)

		    if (int3220 != 0)
                goto INSN_184D56EA2
            endif

		    INSN_184D56EDF:

		    if ( == 0)
                goto INSN_184D56FD2
            endif

		    System.Boolean boolean35 = netBuffer.ReadBoolean()

		    System.Boolean boolean36 = netBuffer.ReadBoolean()
		    boolean21 = boolean36

		    System.Boolean boolean37 = netBuffer.ReadBoolean()
		    boolean22 = boolean37

		    System.Boolean boolean38 = netBuffer.ReadBoolean()
		    boolean23 = boolean38

		    if (boolean35 == False)
                goto INSN_184D56F36
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single7

		    INSN_184D56F36:

		    if (boolean21 == False)
                goto INSN_184D56F61
            endif

		    System.Single single8 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single8

		    System.Single single9 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single9

		    INSN_184D56F61:

		    if (boolean22 == False)
                goto INSN_184D56F7E
            endif
		    ulong local248 = 0
		    System.Int32 3 = 3

		    System.Int32 int3223 = netBuffer.ReadRangedInteger(local248, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int3223

		    INSN_184D56F7E:

		    if (boolean23 == False)
                goto INSN_184D56FC1
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant163

		    INSN_184D56FC1:

		    System.Boolean boolean39 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean39

		    INSN_184D56FD2:

		    if ( == 0)
                goto INSN_184D5700E
            endif

		    System.Boolean boolean40 = netBuffer.ReadBoolean()

		    if (boolean40 == False)
                goto INSN_184D5700E
            endif
		    ulong local257 = 0
		    System.Int32 31 = 31

		    System.Int32 int3224 = netBuffer.ReadRangedInteger(local257, 31) //(Int32 min, Int32 max)
		    this.StationServants_Servants = int3224

		    INSN_184D5700E:

		    if ( == 0)
                goto INSN_184D57080
            endif

		    System.Boolean boolean41 = netBuffer.ReadBoolean()

		    if (boolean41 == False)
                goto INSN_184D57080
            endif

		    ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId8
		    System.Int64 local263 = 307

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D57080:

		    if ( == 0)
                goto INSN_184D570AE
            endif

		    System.Boolean boolean42 = netBuffer.ReadBoolean()

		    if (boolean42 == False)
                goto INSN_184D570AE
            endif
		    ulong local270 = 0
		    System.Int64 local271 = 255

		    System.Int32 int3225 = netBuffer.ReadRangedInteger(local270, local271) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int3225

		    INSN_184D570AE:

		    if ( == 0)
                goto INSN_184D57120
            endif

		    System.Boolean boolean43 = netBuffer.ReadBoolean()

		    if (boolean43 == False)
                goto INSN_184D57120
            endif

		    ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.UserOwner_Owner = networkId9
		    System.Int64 local277 = 308

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D57120:
		    return


