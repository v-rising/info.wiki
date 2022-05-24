Type: Snapshot_ackkecjdkk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackkecjdkk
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

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_184F3B64E
            endif
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F3B64E
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184F3B64E:

		    if (item == 0)
                goto INSN_184F3B8CA
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184F3B8CA
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local28 = 0

		    if (local28 > lifeTime_Duration)
                goto INSN_184F3B6BB
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_184F3B85D
            endif

		    INSN_184F3B6BB:
		    System.Object[] local29 = new System.Object[4]

		    if (local29 == 0)
                goto INSN_184F3B70F
            endif

		    if (local29 == 0)
                goto INSN_184F3BA3E
            endif

		    INSN_184F3B70F:
		    local29[0] = local29

		    if (local29 == 0)
                goto INSN_184F3B762
            endif

		    if (local29 == 0)
                goto INSN_184F3BA5E
            endif

		    INSN_184F3B762:
		    local29[1] = local29

		    if (local29 == 0)
                goto INSN_184F3B7B2
            endif

		    if (local29 == 0)
                goto INSN_184F3BA7E
            endif

		    INSN_184F3B7B2:
		    local29[2] = local29

		    if (local29 == 0)
                goto INSN_184F3B802
            endif

		    if (local29 == 0)
                goto INSN_184F3BA9E
            endif

		    INSN_184F3B802:
		    local29[3] = local29

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local29) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_184F3B85D:
		    local31 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F3B870
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_184F3B873
            endif

		    INSN_184F3B870:

		    INSN_184F3B873:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F3B887
            endif

		    if (local28 <= 10000)
                goto INSN_184F3B88A
            endif

		    INSN_184F3B887:
		    ulong local38 = 0

		    INSN_184F3B88A:
		    ulong local40 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local38, local40, 10000, local41) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F3B8CA:

		    if (item == 0)
                goto INSN_184F3B93B
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F3B93B
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184F3B93B:

		    if ( == 0)
                goto INSN_184F3BA09
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_184F3B9BD
            endif

		    netBuffer.Write()
		    System.Single single = this.TravelToTarget_EndPositionTarget.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.TravelToTarget_EndPositionTarget.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184F3B9BD:

		    if (string == 0)
                goto INSN_184F3BA09
            endif
		    ProjectM.Network.NetworkId travelToTarget_Target = this.TravelToTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, travelToTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184F3BA09:
		    return
		    throw new System.NullReferenceException()

		    INSN_184F3BA3E:

		    INSN_184F3BA5E:

		    INSN_184F3BA7E:

		    INSN_184F3BA9E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackkecjdkk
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
		        this.EntityCreator_Creator = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (local3 == 0)
                goto INSN_184F3B24A
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184F3B24A
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_184F3B24A:

		    if (local3 == 0)
                goto INSN_184F3B2A3
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184F3B2A3
            endif
		    ulong local25 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local25, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_184F3B2A3:

		    if (local3 == 0)
                goto INSN_184F3B2E2
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184F3B2E2
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpellTarget_Target = networkId3

		    INSN_184F3B2E2:

		    if (local3 == 0)
                goto INSN_184F3B399
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184F3B339
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.TravelToTarget_EndPositionTarget = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this.TravelToTarget_EndPositionTarget.y = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this.TravelToTarget_EndPositionTarget.z = single4

		    INSN_184F3B339:

		    if (boolean6 == False)
                goto INSN_184F3B399
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.TravelToTarget_Target = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F3B399:
		    return


