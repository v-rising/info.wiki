Type: Snapshot_afghjhgcgk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afghjhgcgk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local6 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local7 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame
		ulong local11 = 0

		[instruction error - managed method being called is null]
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local11, local12, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = netBuffer.Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = netBuffer.Length

		    if (length2 > 0)

		        T item2 = netBuffer.Item
		          = .

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()

		        netBuffer.Write()

		        if (local6 > 0xFFF)
		            System.Object[] local22 = new System.Object[4]
		            local22[0] = local22
		            local22[1] = local22
		            local22[2] = local22
		            local22[3] = 0xFFF

		            System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local22) //(String format, Object[] args)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        ulong local29 = 0

		        System.Int32 int32 = netBuffer.WriteRangedInteger(local29, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		        if ( <= 0xFFF)
                    goto INSN_18505C6B7
                endif
		        System.Object[] local31 = new System.Object[4]
		        local31[0] = local31
		        local31[1] = local31
		        local31[2] = local31
		        local31[3] = 0xFFF

		        System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local31) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string2) //(Object message)

		        if ( <= 0xFFF)
                    goto INSN_18505C6B7
                endif

		        INSN_18505C6B7:
		        ulong local36 = 0
		        ulong local37 = 0

		        System.Int32 int322 = netBuffer.WriteRangedInteger(local37, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		        local6 += 1

		        System.Int32 length3 = netBuffer.Length
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_afghjhgcgk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_InventoryBuffer.Clear()

		    if (int32 > 0)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int322 = netBuffer.ReadInt32()
		        ulong local21 = 0

		        System.Int32 int323 = netBuffer.ReadRangedInteger(local21, 0xFFF) //(Int32 min, Int32 max)
		        ulong local24 = 0

		        System.Int32 int324 = netBuffer.ReadRangedInteger(local24, 0xFFF) //(Int32 min, Int32 max)

		        System.Int32 int325 = buffer_InventoryBuffer.Add()
		        local5 += 1
		    endif
            
		endif
        
		return


