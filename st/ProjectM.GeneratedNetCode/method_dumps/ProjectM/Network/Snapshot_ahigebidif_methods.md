Type: Snapshot_ahigebidif


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ahigebidif
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry>& buffer_Script_BloodKey_SenseCastle_Entry)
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

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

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

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_1835D6497
            endif

		    netBuffer.Write()

		    INSN_1835D6497:

		    if (item == 0)
                goto INSN_1835D64E3
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1835D64E3:
		endif
        

		if ( == local6)
            goto INSN_1835D655F
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_1835D655F
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_1835D655F:

		if (item == 0)
            goto INSN_1835D65D8
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1835D65D8
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_1835D65D8:

		if (item == 0)
            goto INSN_1835D66E7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835D66E7
        endif

		T item2 = netBuffer.Item

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1835D66E7:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ahigebidif
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry> buffer_Script_BloodKey_SenseCastle_Entry)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int64 local6 = 4
		ulong local7 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local7, local6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_1835D6093
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1835D6093:

		    if (boolean3 == False)
                goto INSN_1835D60C4
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_1835D60C4:
		endif
        

		if (local4 == 0)
            goto INSN_1835D6143
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1835D6143
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2
		System.Int64 local29 = 309

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835D6143:

		if (local4 == 0)
            goto INSN_1835D619A
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1835D619A
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1835D619A:

		if ( == 0)
            goto INSN_1835D6275
        endif

		System.Int32 int32 = netBuffer.ReadInt32()

		buffer_Script_BloodKey_SenseCastle_Entry.Clear()

		if (int32 <= 0)
            goto INSN_1835D6275
        endif

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()

		System.Int32 int322 = netBuffer.ReadInt32()
		single = single2
		single = single3

		System.Int32 int323 = buffer_Script_BloodKey_SenseCastle_Entry.Add()

		if (int32 != 0)
            goto INSN_1835D61E6
        endif

		INSN_1835D6275:
		return


