Type: Snapshot_acchjieeeic


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acchjieeeic
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies>& buffer_TeamAllies)
		ulong local6 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)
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

		    if (item != 0)

		        ProjectM.Network.SyncGuid.SerializeGuid()
		    endif
            

		    if (item == 0)
                goto INSN_184FAEACA
            endif
		      = this.

		    netBuffer.WriteFixedString64()

		    INSN_184FAEACA:
		      = this.

		    netBuffer.WriteFixedString64()
		    System.Int32 clanTeam_Tjena = this.ClanTeam_Tjena

		    netBuffer.Write(clanTeam_Tjena) //(Int32 source)
		endif
        

		if (item == 0)
            goto INSN_184FAEBFB
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184FAEBFB
        endif

		ProjectM.Network.Snapshot_TeamAllies item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean = .TryAdd()
		local6 += 1

		System.Int32 length3 = .Length

		INSN_184FAEBFB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acchjieeeic
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies> buffer_TeamAllies)
		ulong local4 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local5, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Guid guid = ProjectM.Network.SyncGuid.DeserializeGuid()
		        this.ClanTeam_ClanGuid = constant22
		    endif
            

		    if (boolean2 == False)
                goto INSN_184FAE74F
            endif

		    Unity.Collections.FixedString64 fixedString64 = .ReadFixedString64()
		    this.ClanTeam_Motto = constant25
		      = fixedString64.
		    this. = 
		    System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		    this.ClanTeam_Motto.bytes.offset0016.byte0014 = byte0014
		    System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		    this.ClanTeam_Motto.bytes.offset0032.byte0014 = byte00142

		    INSN_184FAE74F:

		    if (boolean3 == False)
                goto INSN_184FAE786
            endif

		    Unity.Collections.FixedString64 fixedString642 = .ReadFixedString64()
		    this.ClanTeam_Name = constant28
		      = fixedString642.
		    this. = byte00142
		    System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		    this.ClanTeam_Name.bytes.offset0016.byte0014 = byte00143
		    System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014
		    this.ClanTeam_Name.bytes.offset0032.byte0014 = byte00144

		    INSN_184FAE786:

		    if (boolean4 == False)
                goto INSN_184FAE79B
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.ClanTeam_Tjena = int32
		endif
        

		if (local4 == 0)
            goto INSN_184FAE874
        endif

		System.Int32 int322 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local35 = 0

		if (int322 <= 0)
            goto INSN_184FAE874
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int323 = .Add(networkId) //(T elem)
		local35 += 1

		INSN_184FAE874:
		return


