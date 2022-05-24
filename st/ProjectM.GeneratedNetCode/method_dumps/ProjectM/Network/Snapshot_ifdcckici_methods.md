Type: Snapshot_ifdcckici


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ifdcckici
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 36 = 36
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local29 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local29 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local37 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_1820BCC2F
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local37 += 1

		    System.Int32 length6 = .Length

		    INSN_1820BCC2F:
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_1820BCCA0
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1820BCCA0:
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_1820BCCE7
            endif
		    System.Int32 7 = 7

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1820BCCE7:
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1820BCD22
            endif

		    netBuffer.Write(int32) //(Double source)

		    INSN_1820BCD22:
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1820BCDBD
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_1820BCDBD:
		    System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		    netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		    System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		    netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		    System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		    netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]
		    System.Int32 24 = 24

		    [instruction error - managed method being called is null]
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)
		    System.Boolean health_IsDead = this.Health_IsDead

		    netBuffer.Write(health_IsDead) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_1820BCEBA
            endif
		    System.Single _Value = this.Health_MaxHealth._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1820BCEBA:
		    ulong local84 = 0

		    if (boolean4 == False)
                goto INSN_1820BD0F3
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local84 > health_MaxRecoveryHealth)
                goto INSN_1820BCEE3
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_1820BD086
            endif

		    INSN_1820BCEE3:
		    System.Object[] local86 = new System.Object[4]

		    if (local86 == 0)
                goto INSN_1820BCF38
            endif

		    if (local86 == 0)
                goto INSN_1820BD626
            endif

		    INSN_1820BCF38:
		    local86[0] = local86

		    if (local86 == 0)
                goto INSN_1820BCF8B
            endif

		    if (local86 == 0)
                goto INSN_1820BD646
            endif

		    INSN_1820BCF8B:
		    local86[1] = local86

		    if (local86 == 0)
                goto INSN_1820BCFDB
            endif

		    if (local86 == 0)
                goto INSN_1820BD666
            endif

		    INSN_1820BCFDB:
		    local86[2] = local86

		    if (local86 == 0)
                goto INSN_1820BD02B
            endif

		    if (local86 == 0)
                goto INSN_1820BD686
            endif

		    INSN_1820BD02B:
		    local86[3] = local86

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local86) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_1820BD086:
		    local88 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1820BD099
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_1820BD09C
            endif

		    INSN_1820BD099:

		    INSN_1820BD09C:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1820BD0B0
            endif

		    if (local84 <= 100000)
                goto INSN_1820BD0B3
            endif

		    INSN_1820BD0B0:
		    ulong local95 = 0

		    INSN_1820BD0B3:
		    ulong local97 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local95, local97, 100000, local98) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820BD0F3:

		    if (boolean4 == False)
                goto INSN_1820BD108
            endif

		    netBuffer.Write(local95) //(Double source)

		    INSN_1820BD108:

		    if (boolean4 == False)
                goto INSN_1820BD335
            endif
		    System.Single health_Value = this.Health_Value

		    if (local84 > health_Value)
                goto INSN_1820BD125
            endif

		    if (health_Value <= 100000)
                goto INSN_1820BD2C8
            endif

		    INSN_1820BD125:
		    System.Object[] local101 = new System.Object[4]

		    if (local101 == 0)
                goto INSN_1820BD17A
            endif

		    if (local101 == 0)
                goto INSN_1820BD6A6
            endif

		    INSN_1820BD17A:
		    local101[0] = local101

		    if (local101 == 0)
                goto INSN_1820BD1CD
            endif

		    if (local101 == 0)
                goto INSN_1820BD6CC
            endif

		    INSN_1820BD1CD:
		    local101[1] = local101

		    if (local101 == 0)
                goto INSN_1820BD21D
            endif

		    if (local101 == 0)
                goto INSN_1820BD6EC
            endif

		    INSN_1820BD21D:
		    local101[2] = local101

		    if (local101 == 0)
                goto INSN_1820BD26D
            endif

		    if (local101 == 0)
                goto INSN_1820BD70C
            endif

		    INSN_1820BD26D:
		    local101[3] = local101

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local101) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_1820BD2C8:
		    local103 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820BD2DB
            endif

		    if (health_Value2 <= 100000)
                goto INSN_1820BD2DE
            endif

		    INSN_1820BD2DB:

		    INSN_1820BD2DE:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820BD2F2
            endif

		    if (local84 <= 100000)
                goto INSN_1820BD2F5
            endif

		    INSN_1820BD2F2:
		    ulong local110 = 0

		    INSN_1820BD2F5:
		    ulong local112 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local112, 100000, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820BD335:
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_1820BD3A8
            endif
		    ProjectM.Network.NetworkId respawnPoint_RespawnPointOwner = this.RespawnPoint_RespawnPointOwner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, respawnPoint_RespawnPointOwner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_1820BD3A8:
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]
		    boolean4 = boolean5
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]
		    boolean4 = boolean5

		    netBuffer.Write(boolean5) //(Boolean value)

		    netBuffer.Write(boolean5) //(Boolean value)
		    boolean5 = boolean4

		    netBuffer.Write(boolean5) //(Boolean value)
		    boolean5 = boolean4

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_1820BD450
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_1820BD450:

		    if (boolean5 == False)
                goto INSN_1820BD475
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_1820BD475:

		    if (boolean4 == False)
                goto INSN_1820BD496
            endif
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_1820BD496:

		    if (boolean4 == False)
                goto INSN_1820BD4CF
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_1820BD4CF:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_1820BD524
            endif
		    System.Int32 31 = 31

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1820BD524:
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]
		    int322 = int323

		    netBuffer.Write(int323) //(Boolean value)

		    if (int322 == 0)
                goto INSN_1820BD597
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean6 = .TryAdd()

		    INSN_1820BD597:
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean6) //(Boolean value)

		    if (boolean6 == False)
                goto INSN_1820BD5E0
            endif

		    System.Int32 int324 = netBuffer.WriteRangedInteger()

		    INSN_1820BD5E0:
		    return
		    throw new System.NullReferenceException()

		    INSN_1820BD626:

		    INSN_1820BD646:

		    INSN_1820BD666:

		    INSN_1820BD686:

		    INSN_1820BD6A6:

		    INSN_1820BD6CC:

		    INSN_1820BD6EC:

		    INSN_1820BD70C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ifdcckici
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 13) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		if (local5 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		    if (int32 > 0)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int322 = buffer_CastleBuildingAttachedChildrenBuffer.Add()
		        local6 += 1
		    endif
            

		    if ( == 0)
                goto INSN_1820BC2E9
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_1820BC2E9
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_1820BC2E9:

		    if ( == 0)
                goto INSN_1820BC359
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_1820BC359
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId3

		    [instruction error - managed method being called is null]
		    ulong local49 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820BC359:
		    ulong local50 = 0

		    if ( == 0)
                goto INSN_1820BC386
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1820BC386
            endif
		    ulong local54 = 0
		    System.Int32 7 = 7

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local54, 7) //(Int32 min, Int32 max)
		    this.CastleWorkstation_WorkstationLevel = int325

		    INSN_1820BC386:

		    if ( == 0)
                goto INSN_1820BC3AB
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1820BC3AB
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1820BC3AB:

		    if ( == 0)
                goto INSN_1820BC3C0
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean4

		    INSN_1820BC3C0:

		    if ( == 0)
                goto INSN_1820BC46B
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean6

		    if (boolean5 == False)
                goto INSN_1820BC441
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820BC441:

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean7

		    System.Boolean boolean8 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean8

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean9

		    INSN_1820BC46B:

		    if ( == 0)
                goto INSN_1820BC593
            endif

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean14

		    if (boolean10 == False)
                goto INSN_1820BC4ED
            endif

		    System.Single single = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_1820BC4ED:

		    if (boolean11 == False)
                goto INSN_1820BC537
            endif
		    ulong local91 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local91, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_1820BC537:

		    if (boolean12 == False)
                goto INSN_1820BC54C
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_1820BC54C:

		    if (boolean13 == False)
                goto INSN_1820BC58E
            endif
		    ulong local95 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local95, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_1820BC58E:

		    INSN_1820BC593:

		    if ( == 0)
                goto INSN_1820BC5FF
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    if (boolean15 == False)
                goto INSN_1820BC5FF
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.RespawnPoint_RespawnPointOwner = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820BC5FF:

		    if ( == 0)
                goto INSN_1820BC6E1
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    System.Boolean boolean17 = netBuffer.ReadBoolean()

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    boolean12 = boolean18

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    boolean13 = boolean19

		    if (boolean16 == False)
                goto INSN_1820BC653
            endif

		    System.Single single4 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single4

		    INSN_1820BC653:

		    if (boolean17 == False)
                goto INSN_1820BC678
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		    INSN_1820BC678:

		    if (boolean12 == False)
                goto INSN_1820BC692
            endif
		    ulong local118 = 0
		    System.Int32 3 = 3

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local118, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		    INSN_1820BC692:

		    if (boolean13 == False)
                goto INSN_1820BC6D3
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant138

		    INSN_1820BC6D3:

		    System.Boolean boolean20 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean20

		    INSN_1820BC6E1:

		    if ( == 0)
                goto INSN_1820BC71B
            endif

		    System.Boolean boolean21 = netBuffer.ReadBoolean()

		    if (boolean21 == False)
                goto INSN_1820BC71B
            endif
		    ulong local127 = 0
		    System.Int32 31 = 31

		    System.Int32 int327 = netBuffer.ReadRangedInteger(local127, 31) //(Int32 min, Int32 max)
		    this.StationServants_Servants = int327

		    INSN_1820BC71B:

		    if ( == 0)
                goto INSN_1820BC787
            endif

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    if (boolean22 == False)
                goto INSN_1820BC787
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId6

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820BC787:

		    if ( == 0)
                goto INSN_1820BC7CD
            endif

		    System.Boolean boolean23 = netBuffer.ReadBoolean()

		    if (boolean23 == False)
                goto INSN_1820BC7CD
            endif
		    ulong local138 = 0

		    System.Int32 int328 = netBuffer.ReadRangedInteger(local138, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int328

		    INSN_1820BC7CD:
		    return


