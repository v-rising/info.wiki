Type: Snapshot_aceihfcgifd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aceihfcgifd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184FB7F77
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_184FB7F77:

		    if (item == 0)
                goto INSN_184FB8396
            endif

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local24 = 0

		    System.Int32 length2 = netBuffer.Length

		    if (length2 <= 0)
                goto INSN_184FB8391
            endif

		    T item2 = netBuffer.Item
		      = .

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean = .TryAdd()

		    netBuffer.Write()

		    if (constant49 <= 0xFFF)
                goto INSN_184FB81C6
            endif
		    System.Object[] local30 = new System.Object[4]
		    local30[0] = local30
		    local30[1] = local30
		    local30[2] = local30
		    local30[3] = local30

		    System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local30) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_184FB81C6:
		    ulong local37 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local37, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		    if (item <= 0xFFF)
                goto INSN_184FB8346
            endif
		    System.Object[] local39 = new System.Object[4]
		    local39[0] = local39
		    local39[1] = local39
		    local39[2] = local39
		    local39[3] = local39

		    System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local39) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    if (item <= 0xFFF)
                goto INSN_184FB8346
            endif

		    INSN_184FB8346:
		    ulong local46 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local46, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		    local24 += 1

		    System.Int32 length3 = netBuffer.Length

		    INSN_184FB8391:

		    INSN_184FB8396:

		    if ( == 0)
                goto INSN_184FB8407
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184FB8407
            endif

		    netBuffer.Write(length3) //(Single source)

		    netBuffer.Write(length3) //(Single source)

		    netBuffer.Write(length3) //(Single source)

		    netBuffer.Write(length3) //(Single source)

		    INSN_184FB8407:

		    if (local24 == 0)
                goto INSN_184FB8465
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184FB8465
            endif

		    netBuffer.Write(length3) //(Single source)

		    netBuffer.Write(length3) //(Single source)

		    netBuffer.Write(length3) //(Single source)

		    INSN_184FB8465:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aceihfcgifd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (local4 == 0)
                goto INSN_184FB7B6B
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean2

		    INSN_184FB7B6B:

		    if (local4 == 0)
                goto INSN_184FB7CA8
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_InventoryBuffer.Clear()
		    ulong local24 = 0

		    if (int32 <= 0)
                goto INSN_184FB7C9F
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int322 = netBuffer.ReadInt32()
		    ulong local33 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local33, 0xFFF) //(Int32 min, Int32 max)
		    ulong local36 = 0

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local36, 0xFFF) //(Int32 min, Int32 max)

		    System.Int32 int325 = buffer_InventoryBuffer.Add()
		    local24 += 1

		    INSN_184FB7C9F:

		    INSN_184FB7CA8:

		    if ( == 0)
                goto INSN_184FB7CF9
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184FB7CF9
            endif

		    System.Single single = netBuffer.ReadFloat()

		    System.Single single2 = netBuffer.ReadFloat()

		    System.Single single3 = netBuffer.ReadFloat()

		    System.Single single4 = netBuffer.ReadFloat()

		    INSN_184FB7CF9:

		    if (local4 == 0)
                goto INSN_184FB7D39
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184FB7D39
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    System.Single single6 = netBuffer.ReadFloat()

		    System.Single single7 = netBuffer.ReadFloat()

		    INSN_184FB7D39:
		    return


