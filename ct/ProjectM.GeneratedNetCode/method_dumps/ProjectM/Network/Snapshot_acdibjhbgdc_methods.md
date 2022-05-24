Type: Snapshot_acdibjhbgdc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdibjhbgdc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies>& buffer_TeamAllies)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 3 = 3
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local11, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        ProjectM.Network.Snapshot_TeamAllies item2 = .Item

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        System.Boolean boolean = .TryAdd()
		        local6 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    if (item == 0)
                goto INSN_184FB36BE
            endif
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184FB36BE
            endif

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184FB36BE:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdibjhbgdc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies> buffer_TeamAllies)
		ulong local4 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_TeamAllies.Clear()
		    ulong local15 = 0

		    if (int32 > 0)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int322 = buffer_TeamAllies.Add()
		        local15 += 1
		    endif
            
		endif
        

		if (local4 == 0)
            goto INSN_184FB33F4
        endif

		System.Boolean boolean = netBuffer.ReadBoolean()

		if (boolean == False)
            goto INSN_184FB33F4
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.UserTeam_UserEntity = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FB33F4:
		return


