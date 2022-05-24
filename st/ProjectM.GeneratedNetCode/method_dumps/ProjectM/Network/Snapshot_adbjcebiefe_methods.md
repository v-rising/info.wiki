Type: Snapshot_adbjcebiefe


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbjcebiefe
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 14 = 14
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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

		if (item != 0)
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_1835E116A
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1835E116A
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local24 = 0

		    if (local24 > lifeTime_Duration)
                goto INSN_1835E0F5B
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1835E10FD
            endif

		    INSN_1835E0F5B:
		    System.Object[] local25 = new System.Object[4]

		    if (local25 == 0)
                goto INSN_1835E0FAF
            endif

		    if (local25 == 0)
                goto INSN_1835E136C
            endif

		    INSN_1835E0FAF:
		    local25[0] = local25

		    if (local25 == 0)
                goto INSN_1835E1002
            endif

		    if (local25 == 0)
                goto INSN_1835E138C
            endif

		    INSN_1835E1002:
		    local25[1] = local25

		    if (local25 == 0)
                goto INSN_1835E1052
            endif

		    if (local25 == 0)
                goto INSN_1835E13AC
            endif

		    INSN_1835E1052:
		    local25[2] = local25

		    if (local25 == 0)
                goto INSN_1835E10A2
            endif

		    if (local25 == 0)
                goto INSN_1835E13CC
            endif

		    INSN_1835E10A2:
		    local25[3] = local25

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local25) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1835E10FD:
		    local27 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835E1110
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1835E1113
            endif

		    INSN_1835E1110:

		    INSN_1835E1113:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835E1127
            endif

		    if (local24 <= 10000)
                goto INSN_1835E112A
            endif

		    INSN_1835E1127:
		    ulong local34 = 0

		    INSN_1835E112A:
		    ulong local36 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local34, local36, 10000, local37) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835E116A:

		    if (item == 0)
                goto INSN_1835E11AF
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1835E11AF
            endif
		    System.Int32 6 = 6

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_1835E11AF:

		    if (item == 0)
                goto INSN_1835E1219
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1835E1219
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_1835E1219:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1835E128B
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835E128B:
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_1835E12D4
            endif

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_1835E12D4:
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int322) //(Boolean value)

		    if (int322 == 0)
                goto INSN_1835E132F
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1835E132F:
		    return
		    throw new System.NullReferenceException()

		    INSN_1835E136C:

		    INSN_1835E138C:

		    INSN_1835E13AC:

		    INSN_1835E13CC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbjcebiefe
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_1835E0B29
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1835E0B29
            endif
		    ulong local20 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_1835E0B29:

		    if (local3 == 0)
                goto INSN_1835E0B51
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1835E0B51
            endif
		    ulong local26 = 0
		    System.Int32 6 = 6

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local26, 6) //(Int32 min, Int32 max)
		    this.PlacementDestroyData_DestroyReason = int32

		    INSN_1835E0B51:

		    if (local3 == 0)
                goto INSN_1835E0BA4
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1835E0BA4
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_1835E0BA4:

		    if (local3 == 0)
                goto INSN_1835E0C12
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1835E0C12
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835E0C12:

		    if ( == 0)
                goto INSN_1835E0C41
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1835E0C41
            endif
		    ulong local48 = 0

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local48, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int322

		    INSN_1835E0C41:

		    if ( == 0)
                goto INSN_1835E0C86
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_1835E0C86
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_1835E0C86:
		    return


