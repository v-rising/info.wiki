Type: Snapshot_hikdcfgkb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hikdcfgkb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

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

		    netBuffer.Write()
		endif
        

		if (item == 0)
            goto INSN_183C8DFDB
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_183C8DFD6
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean = .TryAdd()

		netBuffer.Write()

		if (constant47 <= 0xFFF)
            goto INSN_183C8DDFD
        endif
		System.Object[] local27 = new System.Object[4]
		local27[0] = local27
		local27[1] = local27
		local27[2] = local27
		local27[3] = 0xFFF

		System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local27) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_183C8DDFD:
		ulong local34 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local34, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		if (item <= 0xFFF)
            goto INSN_183C8DF85
        endif
		System.Object[] local36 = new System.Object[4]
		local36[0] = local36
		local36[1] = local36
		local36[2] = local36
		local36[3] = 0xFFF

		System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local36) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)

		if (item <= 0xFFF)
            goto INSN_183C8DF85
        endif

		INSN_183C8DF85:
		ulong local43 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local43, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_183C8DFD6:

		INSN_183C8DFDB:

		if ( == 0)
            goto INSN_183C8E050
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_183C8E050
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_183C8E050:

		if (item == 0)
            goto INSN_183C8E0C4
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_183C8E0C4
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_183C8E0C4:

		if (0xFFF == 0)
            goto INSN_183C8E10E
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_183C8E10E
        endif

		System.Int32 int323 = netBuffer.WriteRangedInteger()

		INSN_183C8E10E:

		if ( == 0)
            goto INSN_183C8E171
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(int323) //(Boolean value)

		if (int323 == 0)
            goto INSN_183C8E171
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_183C8E171:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hikdcfgkb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean
		endif
        

		if (local4 == 0)
            goto INSN_183C8D86E
        endif

		System.Int32 int32 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_InventoryBuffer.Clear()
		ulong local21 = 0

		if (int32 <= 0)
            goto INSN_183C8D85F
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int322 = netBuffer.ReadInt32()
		ulong local30 = 0

		System.Int32 int323 = netBuffer.ReadRangedInteger(local30, 0xFFF) //(Int32 min, Int32 max)
		ulong local33 = 0

		System.Int32 int324 = netBuffer.ReadRangedInteger(local33, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int325 = buffer_InventoryBuffer.Add()
		local21 += 1

		INSN_183C8D85F:

		INSN_183C8D86E:

		if ( == 0)
            goto INSN_183C8D8C3
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_183C8D8C3
        endif

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()

		System.Single single4 = netBuffer.ReadFloat()

		INSN_183C8D8C3:

		if (local4 == 0)
            goto INSN_183C8D931
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_183C8D931
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183C8D931:

		if (local4 == 0)
            goto INSN_183C8D95B
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183C8D95B
        endif
		ulong local56 = 0

		System.Int32 int326 = netBuffer.ReadRangedInteger(local56, 255) //(Int32 min, Int32 max)

		INSN_183C8D95B:

		if ( == 0)
            goto INSN_183C8D9A0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183C8D9A0
        endif

		System.Single single5 = netBuffer.ReadFloat()

		System.Single single6 = netBuffer.ReadFloat()

		System.Single single7 = netBuffer.ReadFloat()

		INSN_183C8D9A0:
		return


