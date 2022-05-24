Type: Snapshot_acihcehbbb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acihcehbbb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_182FCAFA8
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_182FCAFA8
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_182FCAFA8:

		    if (item == 0)
                goto INSN_182FCB233
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_182FCB233
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local29 = 0

		    if (local29 > lifeTime_Duration)
                goto INSN_182FCB016
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_182FCB1C6
            endif

		    INSN_182FCB016:
		    System.Object[] local30 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local30 == 0)
                goto INSN_182FCB072
            endif

		    if (local30 == 0)
                goto INSN_182FCB2D5
            endif

		    INSN_182FCB072:
		    local30[0] = local30
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    if (local30 == 0)
                goto INSN_182FCB0C7
            endif

		    if (local30 == 0)
                goto INSN_182FCB2F5
            endif

		    INSN_182FCB0C7:
		    local30[1] = local30

		    if (local34 == 0)
                goto INSN_182FCB119
            endif

		    if (local34 == 0)
                goto INSN_182FCB315
            endif

		    INSN_182FCB119:
		    local30[2] = local34

		    if (local34 == 0)
                goto INSN_182FCB16B
            endif

		    if (local34 == 0)
                goto INSN_182FCB335
            endif

		    INSN_182FCB16B:
		    local30[3] = local34

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local30) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration3 = this.LifeTime_Duration

		    INSN_182FCB1C6:
		    lifeTime_Duration2 = lifeTime_Duration3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182FCB1D9
            endif

		    if (lifeTime_Duration3 <= 10000)
                goto INSN_182FCB1DC
            endif

		    INSN_182FCB1D9:

		    INSN_182FCB1DC:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182FCB1F0
            endif

		    if (local29 <= 10000)
                goto INSN_182FCB1F3
            endif

		    INSN_182FCB1F0:
		    ulong local42 = 0

		    INSN_182FCB1F3:
		    ulong local44 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local42, local44, 10000, local45) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182FCB233:

		    if (item == 0)
                goto INSN_182FCB2A5
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_182FCB2A5
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_182FCB2A5:
		    return
		    throw new System.NullReferenceException()

		    INSN_182FCB2D5:

		    INSN_182FCB2F5:

		    INSN_182FCB315:

		    INSN_182FCB335:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acihcehbbb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityCreator_Creator = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (local3 == 0)
                goto INSN_182FCAC3E
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_182FCAC3E
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_182FCAC3E:

		    if (local3 == 0)
                goto INSN_182FCAC93
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_182FCAC93
            endif
		    ulong local25 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local25, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_182FCAC93:

		    if (local3 == 0)
                goto INSN_182FCAD01
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_182FCAD01
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FCAD01:
		    return


