Type: Snapshot_gbchjfieb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gbchjfieb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 3) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_183641EFA
            endif
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183641EFA
            endif
		    ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_183641EFA:

		    if (item == 0)
                goto INSN_183642197
            endif
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_183642197
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local28 = 0

		    if (local28 > lifeTime_Duration)
                goto INSN_183641F68
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_183642117
            endif

		    INSN_183641F68:
		    System.Object[] local29 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local29 == 0)
                goto INSN_183641FC3
            endif

		    if (local29 == 0)
                goto INSN_1836421B1
            endif

		    INSN_183641FC3:
		    local29[0] = local29
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    if (local29 == 0)
                goto INSN_183642018
            endif

		    if (local29 == 0)
                goto INSN_1836421D1
            endif

		    INSN_183642018:
		    local29[1] = local29

		    if (local33 == 0)
                goto INSN_18364206A
            endif

		    if (local33 == 0)
                goto INSN_1836421F1
            endif

		    INSN_18364206A:
		    local29[2] = local33

		    if (local33 == 0)
                goto INSN_1836420BC
            endif

		    if (local33 == 0)
                goto INSN_183642211
            endif

		    INSN_1836420BC:
		    local29[3] = local33

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local29) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration3 = this.LifeTime_Duration

		    INSN_183642117:
		    lifeTime_Duration2 = lifeTime_Duration3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18364212A
            endif

		    if (lifeTime_Duration3 <= 10000)
                goto INSN_18364212D
            endif

		    INSN_18364212A:

		    INSN_18364212D:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183642141
            endif

		    if (local28 <= 10000)
                goto INSN_183642144
            endif

		    INSN_183642141:
		    ulong local41 = 0

		    INSN_183642144:
		    ulong local43 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local41, local43, 10000, local44) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_183642197:
		    return
		    throw new System.NullReferenceException()

		    INSN_1836421B1:

		    INSN_1836421D1:

		    INSN_1836421F1:

		    INSN_183642211:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_gbchjfieb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 3) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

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
                goto INSN_183641C27
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183641C27
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EntityOwner_Owner = networkId2

		    INSN_183641C27:

		    if (local3 == 0)
                goto INSN_183641C81
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_183641C81
            endif
		    ulong local22 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local22, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_183641C81:
		    return


