Type: Snapshot_cjjjckihek


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjjjckihek
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 11 = 11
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
                goto INSN_184F27DA1
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F27DA1
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local22 = 0

		    if (local22 > lifeTime_Duration)
                goto INSN_184F27B92
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184F27D34
            endif

		    INSN_184F27B92:
		    System.Object[] local23 = new System.Object[4]

		    if (local23 == 0)
                goto INSN_184F27BE6
            endif

		    if (local23 == 0)
                goto INSN_184F27F74
            endif

		    INSN_184F27BE6:
		    local23[0] = local23

		    if (local23 == 0)
                goto INSN_184F27C39
            endif

		    if (local23 == 0)
                goto INSN_184F27F94
            endif

		    INSN_184F27C39:
		    local23[1] = local23

		    if (local23 == 0)
                goto INSN_184F27C89
            endif

		    if (local23 == 0)
                goto INSN_184F27FB4
            endif

		    INSN_184F27C89:
		    local23[2] = local23

		    if (local23 == 0)
                goto INSN_184F27CD9
            endif

		    if (local23 == 0)
                goto INSN_184F27FD4
            endif

		    INSN_184F27CD9:
		    local23[3] = local23

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_184F27D34:
		    local25 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F27D47
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_184F27D4A
            endif

		    INSN_184F27D47:

		    INSN_184F27D4A:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F27D5E
            endif

		    if (local22 <= 10000)
                goto INSN_184F27D61
            endif

		    INSN_184F27D5E:
		    ulong local32 = 0

		    INSN_184F27D61:
		    ulong local34 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local32, local34, 10000, local35) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F27DA1:

		    if (item == 0)
                goto INSN_184F27E12
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F27E12
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184F27E12:

		    if (item == 0)
                goto INSN_184F27EC8
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F27E93
            endif

		    netBuffer.Write()
		    System.Single single = this.TargetAoE_EndPosition.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.TargetAoE_EndPosition.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184F27E93:

		    if (string == 0)
                goto INSN_184F27EC8
            endif

		    netBuffer.Write()
		    System.Single single3 = this.TargetAoE_StartPosition.y

		    netBuffer.Write(single3) //(Single source)
		    System.Single single4 = this.TargetAoE_StartPosition.z

		    netBuffer.Write(single4) //(Single source)

		    INSN_184F27EC8:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F27F3A
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F27F3A:
		    return
		    throw new System.NullReferenceException()

		    INSN_184F27F74:

		    INSN_184F27F94:

		    INSN_184F27FB4:

		    INSN_184F27FD4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjjjckihek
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
                goto INSN_184F277BB
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184F277BB
            endif
		    ulong local18 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local18, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184F277BB:

		    if (local3 == 0)
                goto INSN_184F277FA
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184F277FA
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpellTarget_Target = networkId2

		    INSN_184F277FA:

		    if (local3 == 0)
                goto INSN_184F2787C
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184F2784A
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.TargetAoE_EndPosition = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.TargetAoE_EndPosition.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.TargetAoE_EndPosition.z = single4

		    INSN_184F2784A:

		    if (boolean5 == False)
                goto INSN_184F2787C
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.TargetAoE_StartPosition = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.TargetAoE_StartPosition.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.TargetAoE_StartPosition.z = single7

		    INSN_184F2787C:

		    if (local3 == 0)
                goto INSN_184F278EA
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184F278EA
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F278EA:
		    return


