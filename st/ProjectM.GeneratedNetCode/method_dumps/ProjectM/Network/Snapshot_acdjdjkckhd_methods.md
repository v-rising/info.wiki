Type: Snapshot_acdjdjkckhd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdjdjkckhd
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

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_1837F7CE1
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837F7CE1
            endif
		    ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1837F7CE1:

		    if (item == 0)
                goto INSN_1837F7D5A
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_1837F7D5A
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1837F7D5A:

		    if (item == 0)
                goto INSN_1837F7FD9
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_1837F7FD9
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local35 = 0

		    if (local35 > lifeTime_Duration)
                goto INSN_1837F7DCA
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_1837F7F6C
            endif

		    INSN_1837F7DCA:
		    System.Object[] local36 = new System.Object[4]

		    if (local36 == 0)
                goto INSN_1837F7E1E
            endif

		    if (local36 == 0)
                goto INSN_1837F80F0
            endif

		    INSN_1837F7E1E:
		    local36[0] = local36

		    if (local36 == 0)
                goto INSN_1837F7E71
            endif

		    if (local36 == 0)
                goto INSN_1837F8110
            endif

		    INSN_1837F7E71:
		    local36[1] = local36

		    if (local36 == 0)
                goto INSN_1837F7EC1
            endif

		    if (local36 == 0)
                goto INSN_1837F8130
            endif

		    INSN_1837F7EC1:
		    local36[2] = local36

		    if (local36 == 0)
                goto INSN_1837F7F11
            endif

		    if (local36 == 0)
                goto INSN_1837F8150
            endif

		    INSN_1837F7F11:
		    local36[3] = local36

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local36) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_1837F7F6C:
		    local38 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837F7F7F
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_1837F7F82
            endif

		    INSN_1837F7F7F:

		    INSN_1837F7F82:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837F7F96
            endif

		    if (local35 <= 10000)
                goto INSN_1837F7F99
            endif

		    INSN_1837F7F96:
		    ulong local45 = 0

		    INSN_1837F7F99:
		    ulong local47 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local45, local47, 10000, local48) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1837F7FD9:

		    if ( == 0)
                goto INSN_1837F804B
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1837F804B
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1837F804B:

		    if ( == 0)
                goto INSN_1837F80BD
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1837F80BD
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1837F80BD:
		    return
		    throw new System.NullReferenceException()

		    INSN_1837F80F0:

		    INSN_1837F8110:

		    INSN_1837F8130:

		    INSN_1837F8150:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdjdjkckhd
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
		        this.AbilityTarget_Target = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (local3 == 0)
                goto INSN_1837F78D2
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_1837F78D2
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityCreator_Creator = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837F78D2:

		    if (local3 == 0)
                goto INSN_1837F7919
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1837F7919
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId3

		    INSN_1837F7919:

		    if (local3 == 0)
                goto INSN_1837F797A
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_1837F797A
            endif
		    ulong local33 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local33, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_1837F797A:

		    if ( == 0)
                goto INSN_1837F79BE
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1837F79BE
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpellTarget_Target = networkId4

		    INSN_1837F79BE:

		    if ( == 0)
                goto INSN_1837F7A2E
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1837F7A2E
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1837F7A2E:
		    return


