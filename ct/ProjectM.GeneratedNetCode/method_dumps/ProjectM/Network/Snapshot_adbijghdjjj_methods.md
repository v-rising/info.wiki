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
                goto INSN_184D7BE67
            endif

		    netBuffer.Write()

		    INSN_184D7BE67:

		    if (item == 0)
                goto INSN_184D7BEBA
            endif
		    ProjectM.Network.NetworkId abilityGroupSlot_PreviousStateEntity = this.AbilityGroupSlot_PreviousStateEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupSlot_PreviousStateEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184D7BEBA:

		    if (item == 0)
                goto INSN_184D7C0A7
            endif
		    System.Int32 abilityGroupSlot_SlotId = this.AbilityGroupSlot_SlotId

		    if (abilityGroupSlot_SlotId <= 127)
                goto INSN_184D7C084
            endif
		    System.Object[] local32 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		    if (local32 == 0)
                goto INSN_184D7BF36
            endif

		    if (local32 == 0)
                goto INSN_184D7C111
            endif

		    INSN_184D7BF36:
		    local32[0] = local32
		    System.Int32 abilityGroupSlot_SlotId2 = this.AbilityGroupSlot_SlotId

		    if (abilityGroupSlot_SlotId2 == 0)
                goto INSN_184D7BF87
            endif

		    if (abilityGroupSlot_SlotId2 == 0)
                goto INSN_184D7C131
            endif

		    INSN_184D7BF87:
		    local32[1] = abilityGroupSlot_SlotId2

		    if (local36 == 0)
                goto INSN_184D7BFD9
            endif

		    if (local36 == 0)
                goto INSN_184D7C151
            endif

		    INSN_184D7BFD9:
		    local32[2] = local36

		    if (local38 == 0)
                goto INSN_184D7C028
            endif

		    if (local38 == 0)
                goto INSN_184D7C171
            endif

		    INSN_184D7C028:
		    local32[3] = local38

		    System.String string = System.String.Format("Synced Integer '(int)AbilityGroupSlot_SlotId' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 abilityGroupSlot_SlotId3 = this.AbilityGroupSlot_SlotId

		    INSN_184D7C084:
		    ulong local45 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local45, 127, 127) //(Int32 min, Int32 max, Int32 value)

		    INSN_184D7C0A7:

		    if ( == 0)
                goto INSN_184D7C0F7
            endif
		    ProjectM.Network.NetworkId abilityGroupSlot_StateEntity = this.AbilityGroupSlot_StateEntity

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityGroupSlot_StateEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_184D7C111:

		INSN_184D7C131:

		INSN_184D7C151:

		INSN_184D7C171:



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
                goto INSN_184D7BAFA
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int32.
		    this.AbilityGroupSlot_GroupGuid._Identifier = int32

		    INSN_184D7BAFA:

		    if (boolean3 == False)
                goto INSN_184D7BB61
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityGroupSlot_PreviousStateEntity = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D7BB61:

		    if ( == 0)
                goto INSN_184D7BB80
            endif
		    ulong local32 = 0
		    System.Int32 127 = 127

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local32, 127) //(Int32 min, Int32 max)
		    this.AbilityGroupSlot_SlotId = int322

		    INSN_184D7BB80:

		    if ( == 0)
                goto INSN_184D7BBE1
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityGroupSlot_StateEntity = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D7BBE1:
		endif
        
		return


