Type: Snapshot_adbijghdjjj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbijghdjjj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)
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

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    else
		    endif
            

		    if (item == 0)
                goto INSN_1835E0627
            endif

		    netBuffer.Write()

		    INSN_1835E0627:

		    if (item == 0)
                goto INSN_1835E067A
            endif
		    ProjectM.Network.NetworkId abilityGroupSlot_PreviousStateEntity = this.AbilityGroupSlot_PreviousStateEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupSlot_PreviousStateEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1835E067A:

		    if (item == 0)
                goto INSN_1835E0867
            endif
		    System.Int32 abilityGroupSlot_SlotId = this.AbilityGroupSlot_SlotId

		    if (abilityGroupSlot_SlotId <= 127)
                goto INSN_1835E0844
            endif
		    System.Object[] local32 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local32 == 0)
                goto INSN_1835E06F6
            endif

		    if (local32 == 0)
                goto INSN_1835E08D1
            endif

		    INSN_1835E06F6:
		    local32[0] = local32
		    System.Int32 abilityGroupSlot_SlotId2 = this.AbilityGroupSlot_SlotId

		    if (abilityGroupSlot_SlotId2 == 0)
                goto INSN_1835E0747
            endif

		    if (abilityGroupSlot_SlotId2 == 0)
                goto INSN_1835E08F1
            endif

		    INSN_1835E0747:
		    local32[1] = abilityGroupSlot_SlotId2

		    if (local36 == 0)
                goto INSN_1835E0799
            endif

		    if (local36 == 0)
                goto INSN_1835E0911
            endif

		    INSN_1835E0799:
		    local32[2] = local36

		    if (local38 == 0)
                goto INSN_1835E07E8
            endif

		    if (local38 == 0)
                goto INSN_1835E0931
            endif

		    INSN_1835E07E8:
		    local32[3] = local38

		    System.String string = System.String.Format("Synced Integer '(int)AbilityGroupSlot_SlotId' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 abilityGroupSlot_SlotId3 = this.AbilityGroupSlot_SlotId

		    INSN_1835E0844:
		    ulong local45 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local45, 127, 127) //(Int32 min, Int32 max, Int32 value)

		    INSN_1835E0867:

		    if ( == 0)
                goto INSN_1835E08B7
            endif
		    ProjectM.Network.NetworkId abilityGroupSlot_StateEntity = this.AbilityGroupSlot_StateEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupSlot_StateEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1835E08D1:

		INSN_1835E08F1:

		INSN_1835E0911:

		INSN_1835E0931:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbijghdjjj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.AbilityGroupSlot_AbilityBar = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    else
		    endif
            

		    if (boolean2 == False)
                goto INSN_1835E02BA
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int32.
		    this.AbilityGroupSlot_GroupGuid._Identifier = int32

		    INSN_1835E02BA:

		    if (boolean3 == False)
                goto INSN_1835E0321
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityGroupSlot_PreviousStateEntity = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835E0321:

		    if ( == 0)
                goto INSN_1835E0340
            endif
		    ulong local32 = 0
		    System.Int32 127 = 127

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local32, 127) //(Int32 min, Int32 max)
		    this.AbilityGroupSlot_SlotId = int322

		    INSN_1835E0340:

		    if ( == 0)
                goto INSN_1835E03A1
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityGroupSlot_StateEntity = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835E03A1:
		endif
        
		return


