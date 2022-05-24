Type: Snapshot_acfdjbbjgcc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfdjbbjgcc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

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
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_18373E843
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_18373E843:

		    if (item == 0)
                goto INSN_18373EC65
            endif

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = netBuffer.Length

		    if (length2 <= 0)
                goto INSN_18373EC60
            endif

		    T item2 = netBuffer.Item
		      = .

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean = .TryAdd()

		    netBuffer.Write()

		    if (constant52 <= 0xFFF)
                goto INSN_18373EA8D
            endif
		    System.Object[] local32 = new System.Object[4]
		    local32[0] = local32
		    local32[1] = local32
		    local32[2] = local32
		    local32[3] = 0xFFF

		    System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local32) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_18373EA8D:
		    ulong local39 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local39, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		    if (item <= 0xFFF)
                goto INSN_18373EC15
            endif
		    System.Object[] local41 = new System.Object[4]
		    local41[0] = local41
		    local41[1] = local41
		    local41[2] = local41
		    local41[3] = 0xFFF

		    System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local41) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    if (item <= 0xFFF)
                goto INSN_18373EC15
            endif

		    INSN_18373EC15:
		    ulong local48 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local48, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		     += 1

		    System.Int32 length3 = netBuffer.Length

		    INSN_18373EC60:

		    INSN_18373EC65:

		    if ( == 0)
                goto INSN_18373ECDA
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_18373ECDA
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_18373ECDA:

		    if (0xFFF == 0)
                goto INSN_18373ED4E
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_18373ED4E
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18373ED4E:

		    if ( == 0)
                goto INSN_18373ED9A
            endif
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean2) //(Boolean value)

		    if (boolean2 == False)
                goto INSN_18373ED9A
            endif

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_18373ED9A:

		    if ( == 0)
                goto INSN_18373EDFD
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int323) //(Boolean value)

		    if (int323 == 0)
                goto INSN_18373EDFD
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_18373EDFD:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acfdjbbjgcc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (local4 == 0)
                goto INSN_18373E375
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean2

		    INSN_18373E375:

		    if (local4 == 0)
                goto INSN_18373E4B8
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_InventoryBuffer.Clear()
		    ulong local26 = 0

		    if (int32 <= 0)
                goto INSN_18373E4AF
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int322 = netBuffer.ReadInt32()
		    ulong local35 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local35, 0xFFF) //(Int32 min, Int32 max)
		    ulong local38 = 0

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local38, 0xFFF) //(Int32 min, Int32 max)

		    System.Int32 int325 = buffer_InventoryBuffer.Add()
		    local26 += 1

		    INSN_18373E4AF:

		    INSN_18373E4B8:

		    if ( == 0)
                goto INSN_18373E509
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_18373E509
            endif

		    System.Single single = netBuffer.ReadFloat()

		    System.Single single2 = netBuffer.ReadFloat()

		    System.Single single3 = netBuffer.ReadFloat()

		    System.Single single4 = netBuffer.ReadFloat()

		    INSN_18373E509:

		    if (local4 == 0)
                goto INSN_18373E577
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_18373E577
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_18373E577:

		    if ( == 0)
                goto INSN_18373E5A2
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_18373E5A2
            endif
		    ulong local61 = 0

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local61, 255) //(Int32 min, Int32 max)

		    INSN_18373E5A2:

		    if ( == 0)
                goto INSN_18373E5E4
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_18373E5E4
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    System.Single single6 = netBuffer.ReadFloat()

		    System.Single single7 = netBuffer.ReadFloat()

		    INSN_18373E5E4:
		    return


