Type: Snapshot_acggfcbekbj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acggfcbekbj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_184F04E81
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F04E81
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local22 = 0

		    if (local22 > lifeTime_Duration)
                goto INSN_184F04C72
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184F04E14
            endif

		    INSN_184F04C72:
		    System.Object[] local23 = new System.Object[4]

		    if (local23 == 0)
                goto INSN_184F04CC6
            endif

		    if (local23 == 0)
                goto INSN_184F04FF1
            endif

		    INSN_184F04CC6:
		    local23[0] = local23

		    if (local23 == 0)
                goto INSN_184F04D19
            endif

		    if (local23 == 0)
                goto INSN_184F05011
            endif

		    INSN_184F04D19:
		    local23[1] = local23

		    if (local23 == 0)
                goto INSN_184F04D69
            endif

		    if (local23 == 0)
                goto INSN_184F05031
            endif

		    INSN_184F04D69:
		    local23[2] = local23

		    if (local23 == 0)
                goto INSN_184F04DB9
            endif

		    if (local23 == 0)
                goto INSN_184F05051
            endif

		    INSN_184F04DB9:
		    local23[3] = local23

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_184F04E14:
		    local25 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F04E27
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_184F04E2A
            endif

		    INSN_184F04E27:

		    INSN_184F04E2A:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F04E3E
            endif

		    if (local22 <= 10000)
                goto INSN_184F04E41
            endif

		    INSN_184F04E3E:
		    ulong local32 = 0

		    INSN_184F04E41:
		    ulong local34 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 10000, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F04E81:

		    if (item == 0)
                goto INSN_184F04EEB
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F04EEB
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184F04EEB:

		    if (item == 0)
                goto INSN_184F04F5C
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F04F5C
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F04F5C:
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_184F04FB7
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184F04FB7:
		    return
		    throw new System.NullReferenceException()

		    INSN_184F04FF1:

		    INSN_184F05011:

		    INSN_184F05031:

		    INSN_184F05051:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acggfcbekbj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_184F048CC
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184F048CC
            endif
		    ulong local18 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local18, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184F048CC:

		    if (local3 == 0)
                goto INSN_184F0491F
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184F0491F
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_184F0491F:

		    if (local3 == 0)
                goto INSN_184F0498D
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184F0498D
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F0498D:

		    if (local3 == 0)
                goto INSN_184F049D0
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184F049D0
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_184F049D0:
		    return


