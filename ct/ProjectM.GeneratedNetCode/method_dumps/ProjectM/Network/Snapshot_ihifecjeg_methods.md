Type: Snapshot_ihifecjeg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ihifecjeg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		System.Int32 32 = 32
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local11, 11) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local27 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local27 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = netBuffer.Length

		    netBuffer.Write(length4) //(Int32 source)
		    ulong local35 = 0

		    System.Int32 length5 = netBuffer.Length

		    if (length5 <= 0)
                goto INSN_183C948DF
            endif

		    ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item3 = netBuffer.Item

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()
		    local35 += 1

		    System.Int32 length6 = .Length

		    INSN_183C948DF:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length6) //(Boolean value)

		    if (length6 == 0)
                goto INSN_183C94950
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean3 = .TryAdd()

		    INSN_183C94950:
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_183C9498B
            endif

		    netBuffer.Write(boolean3) //(Double source)

		    INSN_183C9498B:
		    System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		    netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)
		    System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		    netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_183C94A26
            endif
		    ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_183C94A26:
		    System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		    netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		    System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		    netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		    System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		    netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)
		    System.Int32 20 = 20

		    [instruction error - managed method being called is null]
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]
		    System.Int32 23 = 23

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)

		    netBuffer.Write(boolean4) //(Boolean value)
		    System.Boolean health_IsDead = this.Health_IsDead

		    netBuffer.Write(health_IsDead) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_183C94B23
            endif
		    System.Single _Value = this.Health_MaxHealth._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_183C94B23:
		    ulong local76 = 0

		    if (boolean4 == False)
                goto INSN_183C94D5C
            endif
		    System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		    if (local76 > health_MaxRecoveryHealth)
                goto INSN_183C94B4C
            endif

		    if (health_MaxRecoveryHealth <= 100000)
                goto INSN_183C94CEF
            endif

		    INSN_183C94B4C:
		    System.Object[] local78 = new System.Object[4]

		    if (local78 == 0)
                goto INSN_183C94BA1
            endif

		    if (local78 == 0)
                goto INSN_183C951EB
            endif

		    INSN_183C94BA1:
		    local78[0] = local78

		    if (local78 == 0)
                goto INSN_183C94BF4
            endif

		    if (local78 == 0)
                goto INSN_183C9520B
            endif

		    INSN_183C94BF4:
		    local78[1] = local78

		    if (local78 == 0)
                goto INSN_183C94C44
            endif

		    if (local78 == 0)
                goto INSN_183C9522B
            endif

		    INSN_183C94C44:
		    local78[2] = local78

		    if (local78 == 0)
                goto INSN_183C94C94
            endif

		    if (local78 == 0)
                goto INSN_183C9524B
            endif

		    INSN_183C94C94:
		    local78[3] = local78

		    System.String string = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local78) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		    INSN_183C94CEF:
		    local80 = health_MaxRecoveryHealth2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183C94D02
            endif

		    if (health_MaxRecoveryHealth2 <= 100000)
                goto INSN_183C94D05
            endif

		    INSN_183C94D02:

		    INSN_183C94D05:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183C94D19
            endif

		    if (local76 <= 100000)
                goto INSN_183C94D1C
            endif

		    INSN_183C94D19:
		    ulong local87 = 0

		    INSN_183C94D1C:
		    ulong local89 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local87, local89, 100000, local90) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C94D5C:

		    if (boolean4 == False)
                goto INSN_183C94D71
            endif

		    netBuffer.Write(local87) //(Double source)

		    INSN_183C94D71:

		    if (boolean4 == False)
                goto INSN_183C94F9E
            endif
		    System.Single health_Value = this.Health_Value

		    if (local76 > health_Value)
                goto INSN_183C94D8E
            endif

		    if (health_Value <= 100000)
                goto INSN_183C94F31
            endif

		    INSN_183C94D8E:
		    System.Object[] local93 = new System.Object[4]

		    if (local93 == 0)
                goto INSN_183C94DE3
            endif

		    if (local93 == 0)
                goto INSN_183C9526B
            endif

		    INSN_183C94DE3:
		    local93[0] = local93

		    if (local93 == 0)
                goto INSN_183C94E36
            endif

		    if (local93 == 0)
                goto INSN_183C95291
            endif

		    INSN_183C94E36:
		    local93[1] = local93

		    if (local93 == 0)
                goto INSN_183C94E86
            endif

		    if (local93 == 0)
                goto INSN_183C952B1
            endif

		    INSN_183C94E86:
		    local93[2] = local93

		    if (local93 == 0)
                goto INSN_183C94ED6
            endif

		    if (local93 == 0)
                goto INSN_183C952D1
            endif

		    INSN_183C94ED6:
		    local93[3] = local93

		    System.String string2 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local93) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single health_Value2 = this.Health_Value

		    INSN_183C94F31:
		    local95 = health_Value2

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C94F44
            endif

		    if (health_Value2 <= 100000)
                goto INSN_183C94F47
            endif

		    INSN_183C94F44:

		    INSN_183C94F47:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_183C94F5B
            endif

		    if (local76 <= 100000)
                goto INSN_183C94F5E
            endif

		    INSN_183C94F5B:
		    ulong local102 = 0

		    INSN_183C94F5E:
		    ulong local104 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local102, local104, 100000, local105) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183C94F9E:
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)
		    System.Int32 25 = 25

		    [instruction error - managed method being called is null]
		    System.Int32 26 = 26

		    [instruction error - managed method being called is null]
		    System.Int32 27 = 27

		    [instruction error - managed method being called is null]
		    System.Int32 28 = 28

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string2 == 0)
                goto INSN_183C9505B
            endif
		    System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		    netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		    INSN_183C9505B:

		    if (string2 == 0)
                goto INSN_183C95080
            endif

		    netBuffer.Write()
		    System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		    netBuffer.Write(single) //(Single source)

		    INSN_183C95080:

		    if (string2 == 0)
                goto INSN_183C950A1
            endif
		    System.Int32 3 = 3

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183C950A1:

		    if (string2 == 0)
                goto INSN_183C950DA
            endif

		    ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		    INSN_183C950DA:
		    System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		    netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		    System.Int32 30 = 30

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_183C9515C
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean5 = .TryAdd()

		    INSN_183C9515C:
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean5) //(Boolean value)

		    if (boolean5 == False)
                goto INSN_183C951A5
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_183C951A5:
		    return
		    throw new System.NullReferenceException()

		    INSN_183C951EB:

		    INSN_183C9520B:

		    INSN_183C9522B:

		    INSN_183C9524B:

		    INSN_183C9526B:

		    INSN_183C95291:

		    INSN_183C952B1:

		    INSN_183C952D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ihifecjeg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local5, local7, 11) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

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
                goto INSN_183C94079
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()

		    if (int323 <= 0)
                goto INSN_183C94079
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int324 = .Add(networkId2) //(T elem)
		    local6 += 1

		    INSN_183C94079:

		    if ( == 0)
                goto INSN_183C940E9
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_183C940E9
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId3

		    [instruction error - managed method being called is null]
		    ulong local47 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C940E9:
		    ulong local48 = 0

		    if ( == 0)
                goto INSN_183C94111
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183C94111
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183C94111:

		    if ( == 0)
                goto INSN_183C94126
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean3

		    INSN_183C94126:

		    if ( == 0)
                goto INSN_183C941D1
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean5

		    if (boolean4 == False)
                goto INSN_183C941A7
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C941A7:

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean6

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean7

		    System.Boolean boolean8 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean8

		    INSN_183C941D1:

		    if ( == 0)
                goto INSN_183C942F9
            endif

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean13

		    if (boolean9 == False)
                goto INSN_183C94253
            endif

		    System.Single single = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_183C94253:

		    if (boolean10 == False)
                goto INSN_183C9429D
            endif
		    ulong local84 = 0

		    System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local84, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single2

		    INSN_183C9429D:

		    if (boolean11 == False)
                goto INSN_183C942B2
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_183C942B2:

		    if (boolean12 == False)
                goto INSN_183C942F4
            endif
		    ulong local88 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local88, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single3

		    INSN_183C942F4:

		    INSN_183C942F9:

		    if ( == 0)
                goto INSN_183C9430E
            endif

		    System.Boolean boolean14 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean14

		    INSN_183C9430E:

		    if ( == 0)
                goto INSN_183C943F0
            endif

		    System.Boolean boolean15 = netBuffer.ReadBoolean()
		    boolean9 = boolean15

		    System.Boolean boolean16 = netBuffer.ReadBoolean()
		    boolean10 = boolean16

		    System.Boolean boolean17 = netBuffer.ReadBoolean()
		    boolean11 = boolean17

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    boolean12 = boolean18

		    if (boolean9 == False)
                goto INSN_183C94362
            endif

		    System.Single single4 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single4

		    INSN_183C94362:

		    if (boolean10 == False)
                goto INSN_183C94387
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		    INSN_183C94387:

		    if (boolean11 == False)
                goto INSN_183C943A1
            endif
		    ulong local107 = 0
		    System.Int32 3 = 3

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local107, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int325

		    INSN_183C943A1:

		    if (boolean12 == False)
                goto INSN_183C943E2
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant123

		    INSN_183C943E2:

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean19

		    INSN_183C943F0:

		    if ( == 0)
                goto INSN_183C9446C
            endif

		    System.Boolean boolean20 = netBuffer.ReadBoolean()

		    if (boolean20 == False)
                goto INSN_183C9446C
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183C9446C:

		    if ( == 0)
                goto INSN_183C944B2
            endif

		    System.Boolean boolean21 = netBuffer.ReadBoolean()

		    if (boolean21 == False)
                goto INSN_183C944B2
            endif
		    ulong local122 = 0

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local122, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int326

		    INSN_183C944B2:
		    return


