Type: Snapshot_adgbkkgkkc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adgbkkgkkc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_184D8317E
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184D8317E
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local21 = 0

		    if (local21 > lifeTime_Duration)
                goto INSN_184D82F6F
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184D83111
            endif

		    INSN_184D82F6F:
		    System.Object[] local22 = new System.Object[4]

		    if (local22 == 0)
                goto INSN_184D82FC3
            endif

		    if (local22 == 0)
                goto INSN_184D832DF
            endif

		    INSN_184D82FC3:
		    local22[0] = local22

		    if (local22 == 0)
                goto INSN_184D83016
            endif

		    if (local22 == 0)
                goto INSN_184D832FF
            endif

		    INSN_184D83016:
		    local22[1] = local22

		    if (local22 == 0)
                goto INSN_184D83066
            endif

		    if (local22 == 0)
                goto INSN_184D8331F
            endif

		    INSN_184D83066:
		    local22[2] = local22

		    if (local22 == 0)
                goto INSN_184D830B6
            endif

		    if (local22 == 0)
                goto INSN_184D8333F
            endif

		    INSN_184D830B6:
		    local22[3] = local22

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local22) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_184D83111:
		    local24 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D83124
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_184D83127
            endif

		    INSN_184D83124:

		    INSN_184D83127:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184D8313B
            endif

		    if (local21 <= 10000)
                goto INSN_184D8313E
            endif

		    INSN_184D8313B:
		    ulong local31 = 0

		    INSN_184D8313E:
		    ulong local33 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local33, 10000, local34) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D8317E:

		    if (item == 0)
                goto INSN_184D83234
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184D831FF
            endif

		    netBuffer.Write()
		    System.Single single = this.TargetAoE_EndPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.TargetAoE_EndPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184D831FF:

		    if (string == 0)
                goto INSN_184D83234
            endif

		    netBuffer.Write()
		    System.Single single3 = this.TargetAoE_StartPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.TargetAoE_StartPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_184D83234:

		    if (item == 0)
                goto INSN_184D832A5
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184D832A5
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184D832A5:
		    return
		    throw new System.NullReferenceException()

		    INSN_184D832DF:

		    INSN_184D832FF:

		    INSN_184D8331F:

		    INSN_184D8333F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adgbkkgkkc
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
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_184D82BF4
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184D82BF4
            endif
		    ulong local17 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local17, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184D82BF4:

		    if (local3 == 0)
                goto INSN_184D82C76
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184D82C44
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.TargetAoE_EndPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.TargetAoE_EndPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.TargetAoE_EndPosition.z = single4

		    INSN_184D82C44:

		    if (boolean4 == False)
                goto INSN_184D82C76
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.TargetAoE_StartPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.TargetAoE_StartPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.TargetAoE_StartPosition.z = single7

		    INSN_184D82C76:

		    if (local3 == 0)
                goto INSN_184D82CE0
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184D82CE0
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D82CE0:
		    return


