Type: Snapshot_agjkgikkig


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agjkgikkig
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>& buffer_AbilityStateBuffer)
		ulong local6 = 0
		System.Int32 12 = 12
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		    endif
            

		    if (item == 0)
                goto INSN_1835CD6C5
            endif

		    netBuffer.Write()

		    INSN_1835CD6C5:

		    if (item == 0)
                goto INSN_1835CD8A9
            endif
		    System.Int32 abilityGroupState_SlotIndex = this.AbilityGroupState_SlotIndex

		    if (abilityGroupState_SlotIndex <= 127)
                goto INSN_1835CD885
            endif
		    System.Object[] local27 = new System.Object[4]

		    if (local27 == 0)
                goto INSN_1835CD736
            endif

		    if (local27 == 0)
                goto INSN_1835CDB70
            endif

		    INSN_1835CD736:
		    local27[0] = local27
		    System.Int32 abilityGroupState_SlotIndex2 = this.AbilityGroupState_SlotIndex

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1835CD785
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1835CDB90
            endif

		    INSN_1835CD785:
		    local27[1] = abilityGroupState_SlotIndex2
		    ulong local30 = 0

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1835CD7D5
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1835CDBB0
            endif

		    INSN_1835CD7D5:
		    local27[2] = abilityGroupState_SlotIndex2

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1835CD825
            endif

		    if (abilityGroupState_SlotIndex2 == 0)
                goto INSN_1835CDBD0
            endif

		    INSN_1835CD825:
		    local27[3] = abilityGroupState_SlotIndex2

		    System.String string = System.String.Format("Synced Integer '(int)AbilityGroupState_SlotIndex' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local27) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int32 abilityGroupState_SlotIndex3 = this.AbilityGroupState_SlotIndex

		    INSN_1835CD885:
		    ulong local35 = 0
		    ulong local36 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local36, 127, 127) //(Int32 min, Int32 max, Int32 value)
		endif
        

		if (item == 0)
            goto INSN_1835CD98F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local40 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835CD98F
        endif

		ProjectM.Network.Snapshot_AbilityStateBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local40 += 1

		System.Int32 length3 = .Length

		INSN_1835CD98F:

		if ( == 0)
            goto INSN_1835CDA01
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1835CDA01
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1835CDA01:

		if ( == 0)
            goto INSN_1835CDB49
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1835CDAA7
        endif

		netBuffer.Write()

		INSN_1835CDAA7:

		if (length3 == 0)
            goto INSN_1835CDAC8
        endif
		System.Int32 3 = 3

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1835CDAC8:

		if (length3 == 0)
            goto INSN_1835CDAFD
        endif

		netBuffer.Write()
		System.Single single = this.PlaceTilemodelAbility_SpawnTranslation.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.PlaceTilemodelAbility_SpawnTranslation.z

		netBuffer.Write(single2) //(Single source)

		INSN_1835CDAFD:

		if (length3 == 0)
            goto INSN_1835CDB49
        endif
		ProjectM.Network.NetworkId placeTilemodelAbility_TransformedTileModel = this.PlaceTilemodelAbility_TransformedTileModel

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, placeTilemodelAbility_TransformedTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_1835CDB49:
		return
		throw new System.NullReferenceException()

		INSN_1835CDB70:

		INSN_1835CDB90:

		INSN_1835CDBB0:

		INSN_1835CDBD0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agjkgikkig
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer> buffer_AbilityStateBuffer)
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.AbilityGroupState_Character = networkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateComponentWeakRef()
		    endif
            

		    if (boolean2 == False)
                goto INSN_1835CD1F2
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityGroupState_GroupId = int32

		    INSN_1835CD1F2:

		    if (boolean3 == False)
                goto INSN_1835CD20C
            endif
		    ulong local26 = 0
		    System.Int32 127 = 127

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local26, 127) //(Int32 min, Int32 max)
		    this.AbilityGroupState_SlotIndex = int322
		endif
        

		if (local4 == 0)
            goto INSN_1835CD2EC
        endif

		System.Int32 int323 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityStateBuffer.Clear()
		ulong local33 = 0

		if (int323 <= 0)
            goto INSN_1835CD2EC
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int324 = .Add(networkId2) //(T elem)
		local33 += 1

		INSN_1835CD2EC:

		if ( == 0)
            goto INSN_1835CD335
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1835CD335
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1835CD335:

		if ( == 0)
            goto INSN_1835CD436
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1835CD387
        endif

		System.Int32 int325 = netBuffer.ReadInt32()
		this.PlaceTilemodelAbility_PrefabGuid = int325

		INSN_1835CD387:

		if (boolean6 == False)
            goto INSN_1835CD3A1
        endif
		ulong local55 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local55, 3) //(Int32 min, Int32 max)
		this.PlaceTilemodelAbility_SpawnTileRotation = int326

		INSN_1835CD3A1:

		if (boolean7 == False)
            goto INSN_1835CD3D6
        endif

		System.Single single = netBuffer.ReadFloat()
		this.PlaceTilemodelAbility_SpawnTranslation = single

		System.Single single2 = netBuffer.ReadFloat()
		this.PlaceTilemodelAbility_SpawnTranslation.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.PlaceTilemodelAbility_SpawnTranslation.z = single3

		INSN_1835CD3D6:

		if (boolean8 == False)
            goto INSN_1835CD436
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.PlaceTilemodelAbility_TransformedTileModel = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835CD436:
		return


