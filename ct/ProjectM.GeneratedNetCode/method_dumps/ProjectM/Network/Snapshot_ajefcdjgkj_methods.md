Type: Snapshot_ajefcdjgkj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajefcdjgkj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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

		if (item != 0)
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_1849D7E97
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1849D7E97
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local23 = 0

		    if (local23 > lifeTime_Duration)
                goto INSN_1849D7C88
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1849D7E2A
            endif

		    INSN_1849D7C88:
		    System.Object[] local24 = new System.Object[4]

		    if (local24 == 0)
                goto INSN_1849D7CDC
            endif

		    if (local24 == 0)
                goto INSN_1849D8053
            endif

		    INSN_1849D7CDC:
		    local24[0] = local24

		    if (local24 == 0)
                goto INSN_1849D7D2F
            endif

		    if (local24 == 0)
                goto INSN_1849D8073
            endif

		    INSN_1849D7D2F:
		    local24[1] = local24

		    if (local24 == 0)
                goto INSN_1849D7D7F
            endif

		    if (local24 == 0)
                goto INSN_1849D8093
            endif

		    INSN_1849D7D7F:
		    local24[2] = local24

		    if (local24 == 0)
                goto INSN_1849D7DCF
            endif

		    if (local24 == 0)
                goto INSN_1849D80B3
            endif

		    INSN_1849D7DCF:
		    local24[3] = local24

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local24) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1849D7E2A:
		    local26 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1849D7E3D
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1849D7E40
            endif

		    INSN_1849D7E3D:

		    INSN_1849D7E40:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1849D7E54
            endif

		    if (local23 <= 10000)
                goto INSN_1849D7E57
            endif

		    INSN_1849D7E54:
		    ulong local33 = 0

		    INSN_1849D7E57:
		    ulong local35 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local33, local35, 10000, local36) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1849D7E97:

		    if (item == 0)
                goto INSN_1849D7F01
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1849D7F01
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_1849D7F01:

		    if (item == 0)
                goto INSN_1849D7F72
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1849D7F72
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1849D7F72:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1849D7FBB
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1849D7FBB:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1849D8016
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1849D8016:
		    return
		    throw new System.NullReferenceException()

		    INSN_1849D8053:

		    INSN_1849D8073:

		    INSN_1849D8093:

		    INSN_1849D80B3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajefcdjgkj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_1849D78A1
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1849D78A1
            endif
		    ulong local19 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local19, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_1849D78A1:

		    if (local3 == 0)
                goto INSN_1849D78F4
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1849D78F4
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_1849D78F4:

		    if (local3 == 0)
                goto INSN_1849D7962
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1849D7962
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1849D7962:

		    if (local3 == 0)
                goto INSN_1849D798C
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1849D798C
            endif
		    ulong local42 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local42, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int32

		    INSN_1849D798C:

		    if ( == 0)
                goto INSN_1849D79D1
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1849D79D1
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_1849D79D1:
		    return


