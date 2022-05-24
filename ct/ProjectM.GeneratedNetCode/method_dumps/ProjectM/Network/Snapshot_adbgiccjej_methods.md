Type: Snapshot_adbgiccjej


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbgiccjej
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 11 = 11
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
                goto INSN_184D7B253
            endif

		    netBuffer.Write()

		    INSN_184D7B253:

		    if (item == 0)
                goto INSN_184D7B29F
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184D7B29F:
		endif
        

		if (item == 0)
            goto INSN_184D7B31A
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184D7B31A
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184D7B31A:

		if (item == 0)
            goto INSN_184D7B38C
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D7B38C
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184D7B38C:

		if (item == 0)
            goto INSN_184D7B421
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D7B40E
        endif

		netBuffer.Write()
		System.Single single = this.Script_BloodAltar_TrackVBloodUnit_Shared_Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Script_BloodAltar_TrackVBloodUnit_Shared_Position.z

		netBuffer.Write(single2) //(Single source)

		INSN_184D7B40E:

		if (boolean == False)
            goto INSN_184D7B421
        endif

		netBuffer.Write()

		INSN_184D7B421:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbgiccjej
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184D7AED1
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184D7AED1:

		    if (boolean3 == False)
                goto INSN_184D7AF02
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184D7AF02:
		endif
        

		if (local3 == 0)
            goto INSN_184D7AF7D
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184D7AF7D
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D7AF7D:

		if (local3 == 0)
            goto INSN_184D7AFC6
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184D7AFC6
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184D7AFC6:

		if (local3 == 0)
            goto INSN_184D7B031
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184D7B01E
        endif

		System.Single single = netBuffer.ReadFloat()
		this.Script_BloodAltar_TrackVBloodUnit_Shared_Position = single

		System.Single single2 = netBuffer.ReadFloat()
		this.Script_BloodAltar_TrackVBloodUnit_Shared_Position.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Script_BloodAltar_TrackVBloodUnit_Shared_Position.z = single3

		INSN_184D7B01E:

		if (boolean7 == False)
            goto INSN_184D7B031
        endif

		System.Int32 int32 = netBuffer.ReadInt32()
		this.Script_BloodAltar_TrackVBloodUnit_Shared_TrackedUnit = int32

		INSN_184D7B031:
		return


