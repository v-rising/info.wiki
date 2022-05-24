Type: Snapshot_fgfeedggj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fgfeedggj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 38 = 38
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 14) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local30 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local30 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local38 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_183635FCF
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local38 += 1

		    System.Int32 length6 = .Length

		    INSN_183635FCF:
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_183636040
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183636040:
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_183636087
            endif
		    System.Int32 7 = 7

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183636087:
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1836360C2
            endif

		    netBuffer.Write(int32) //(Double source)

		    INSN_1836360C2:
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		    System.Int32 19 = 19

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (int32 == 0)
                goto INSN_18363615D
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_18363615D:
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

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)
		    System.Boolean health_IsDead = this.Health_IsDead

		    netBuffer.Write(health_IsDead) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_18363625A
            endif
		    System.Single _Value = this.Health_MaxHealth._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18363625A:
		    ulong local85 = 0

		    if (boolean4 == False)
                goto INSN_183636493
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local85 > health_MaxRecoveryHealth)
                goto INSN_183636283
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_183636426
            endif

		    INSN_183636283:
		    System.Object[] local87 = new System.Object[4]

		    if (local87 == 0)
                goto INSN_1836362D8
            endif

		    if (local87 == 0)
                goto INSN_183636A00
            endif

		    INSN_1836362D8:
		    local87[0] = local87

		    if (local87 == 0)
                goto INSN_18363632B
            endif

		    if (local87 == 0)
                goto INSN_183636A20
            endif

		    INSN_18363632B:
		    local87[1] = local87

		    if (local87 == 0)
                goto INSN_18363637B
            endif

		    if (local87 == 0)
                goto INSN_183636A40
            endif

		    INSN_18363637B:
		    local87[2] = local87

		    if (local87 == 0)
                goto INSN_1836363CB
            endif

		    if (local87 == 0)
                goto INSN_183636A60
            endif

		    INSN_1836363CB:
		    local87[3] = local87

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local87) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_183636426:
		    local89 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183636439
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_18363643C
            endif

		    INSN_183636439:

		    INSN_18363643C:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183636450
            endif

		    if (local85 <= 100000)
                goto INSN_183636453
            endif

		    INSN_183636450:
		    ulong local96 = 0

		    INSN_183636453:
		    ulong local98 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local96, local98, 100000, local99) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183636493:

		    if (boolean4 == False)
                goto INSN_1836364A8
            endif

		    netBuffer.Write(local96) //(Double source)

		    INSN_1836364A8:

		    if (boolean4 == False)
                goto INSN_1836366D5
            endif
		    System.Single health_Value = this.Health_Value

		    if (local85 > health_Value)
                goto INSN_1836364C5
            endif

		    if (health_Value <= 100000)
                goto INSN_183636668
            endif

		    INSN_1836364C5:
		    System.Object[] local102 = new System.Object[4]

		    if (local102 == 0)
                goto INSN_18363651A
            endif

		    if (local102 == 0)
                goto INSN_183636A80
            endif

		    INSN_18363651A:
		    local102[0] = local102

		    if (local102 == 0)
                goto INSN_18363656D
            endif

		    if (local102 == 0)
                goto INSN_183636AA6
            endif

		    INSN_18363656D:
		    local102[1] = local102

		    if (local102 == 0)
                goto INSN_1836365BD
            endif

		    if (local102 == 0)
                goto INSN_183636AC6
            endif

		    INSN_1836365BD:
		    local102[2] = local102

		    if (local102 == 0)
                goto INSN_18363660D
            endif

		    if (local102 == 0)
                goto INSN_183636AE6
            endif

		    INSN_18363660D:
		    local102[3] = local102

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local102) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_183636668:
		    local104 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18363667B
            endif

		    if (health_Value2 <= 100000)
                goto INSN_18363667E
            endif

		    INSN_18363667B:

		    INSN_18363667E:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183636692
            endif

		    if (local85 <= 100000)
                goto INSN_183636695
            endif

		    INSN_183636692:
		    ulong local111 = 0

		    INSN_183636695:
		    ulong local113 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local111, local113, 100000, local114) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1836366D5:
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_18363670F
            endif
		    System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		    netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		    INSN_18363670F:
		    System.Int32 29 = 29

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_183636782
            endif
		    ProjectM.Network.NetworkId respawnPoint_RespawnPointOwner = this.RespawnPoint_RespawnPointOwner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, respawnPoint_RespawnPointOwner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_183636782:
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]
		    System.Int32 32 = 32

		    [instruction error - managed method being called is null]
		    boolean4 = boolean5
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]
		    boolean4 = boolean5

		    netBuffer.Write(boolean5) //(Boolean value)

		    netBuffer.Write(boolean5) //(Boolean value)
		    boolean5 = boolean4

		    netBuffer.Write(boolean5) //(Boolean value)
		    boolean5 = boolean4

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_18363682A
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_18363682A:

		    if (boolean5 == False)
                goto INSN_18363684F
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_18363684F:

		    if (boolean4 == False)
                goto INSN_183636870
            endif
		    System.Int32 3 = 3

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_183636870:

		    if (boolean4 == False)
                goto INSN_1836368A9
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_1836368A9:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_1836368FE
            endif
		    System.Int32 31 = 31

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_1836368FE:
		    System.Int32 36 = 36

		    [instruction error - managed method being called is null]
		    int322 = int323

		    netBuffer.Write(int323) //(Boolean value)

		    if (int322 == 0)
                goto INSN_183636971
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean6 = .TryAdd()

		    INSN_183636971:
		    System.Int32 37 = 37

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean6) //(Boolean value)

		    if (boolean6 == False)
                goto INSN_1836369BA
            endif

		    System.Int32 int324 = netBuffer.WriteRangedInteger()

		    INSN_1836369BA:
		    return
		    throw new System.NullReferenceException()

		    INSN_183636A00:

		    INSN_183636A20:

		    INSN_183636A40:

		    INSN_183636A60:

		    INSN_183636A80:

		    INSN_183636AA6:

		    INSN_183636AC6:

		    INSN_183636AE6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_fgfeedggj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 14) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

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
		System.Int32 11 = 11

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
                goto INSN_183635659
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_183635659
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_183635659:

		    if ( == 0)
                goto INSN_1836356C9
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_1836356C9
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId3

		    [instruction error - managed method being called is null]
		    ulong local50 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836356C9:
		    ulong local51 = 0

		    if ( == 0)
                goto INSN_1836356F6
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1836356F6
            endif
		    ulong local55 = 0
		    System.Int32 7 = 7

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local55, 7) //(Int32 min, Int32 max)
		    this.CastleWorkstation_WorkstationLevel = int325

		    INSN_1836356F6:

		    if ( == 0)
                goto INSN_18363571B
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_18363571B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18363571B:

		    if ( == 0)
                goto INSN_183635730
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean4

		    INSN_183635730:

		    if ( == 0)
                goto INSN_1836357DB
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean6

		    if (boolean5 == False)
                goto INSN_1836357B1
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1836357B1:

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean7

		    System.Boolean boolean8 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean8

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean9

		    INSN_1836357DB:

		    if ( == 0)
                goto INSN_183635903
            endif

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean14

		    if (boolean10 == False)
                goto INSN_18363585D
            endif

		    System.Single single = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_18363585D:

		    if (boolean11 == False)
                goto INSN_1836358A7
            endif
		    ulong local92 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_1836358A7:

		    if (boolean12 == False)
                goto INSN_1836358BC
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_1836358BC:

		    if (boolean13 == False)
                goto INSN_1836358FE
            endif
		    ulong local96 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local96, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_1836358FE:

		    INSN_183635903:

		    if ( == 0)
                goto INSN_183635926
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    if (boolean15 == False)
                goto INSN_183635926
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.HybridModelSeed_Seed = byte

		    INSN_183635926:

		    if ( == 0)
                goto INSN_183635992
            endif

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean16 == False)
                goto INSN_183635992
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.RespawnPoint_RespawnPointOwner = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183635992:

		    if ( == 0)
                goto INSN_183635A74
            endif

		    System.Boolean boolean17 = netBuffer.ReadBoolean()

		    System.Boolean boolean18 = netBuffer.ReadBoolean()

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    boolean12 = boolean19

		    System.Boolean boolean20 = netBuffer.ReadBoolean()
		    boolean13 = boolean20

		    if (boolean17 == False)
                goto INSN_1836359E6
            endif

		    System.Single single4 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single4

		    INSN_1836359E6:

		    if (boolean18 == False)
                goto INSN_183635A0B
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		    INSN_183635A0B:

		    if (boolean12 == False)
                goto INSN_183635A25
            endif
		    ulong local123 = 0
		    System.Int32 3 = 3

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local123, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		    INSN_183635A25:

		    if (boolean13 == False)
                goto INSN_183635A66
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant142

		    INSN_183635A66:

		    System.Boolean boolean21 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean21

		    INSN_183635A74:

		    if ( == 0)
                goto INSN_183635AAE
            endif

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    if (boolean22 == False)
                goto INSN_183635AAE
            endif
		    ulong local132 = 0
		    System.Int32 31 = 31

		    System.Int32 int327 = netBuffer.ReadRangedInteger(local132, 31) //(Int32 min, Int32 max)
		    this.StationServants_Servants = int327

		    INSN_183635AAE:

		    if ( == 0)
                goto INSN_183635B1A
            endif

		    System.Boolean boolean23 = netBuffer.ReadBoolean()

		    if (boolean23 == False)
                goto INSN_183635B1A
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId6

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183635B1A:

		    if ( == 0)
                goto INSN_183635B60
            endif

		    System.Boolean boolean24 = netBuffer.ReadBoolean()

		    if (boolean24 == False)
                goto INSN_183635B60
            endif
		    ulong local143 = 0

		    System.Int32 int328 = netBuffer.ReadRangedInteger(local143, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int328

		    INSN_183635B60:
		    return


