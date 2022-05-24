Type: Snapshot_adbhchjbgek


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbhchjbgek
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184D7B814
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_184D7B814:

		    if (item == 0)
                goto INSN_184D7B87F
            endif
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184D7B87F
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184D7B87F:

		    if (item == 0)
                goto INSN_184D7B8C8
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184D7B8C8
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_184D7B8C8:

		    if (item == 0)
                goto INSN_184D7B923
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_184D7B923
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184D7B923:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbhchjbgek
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Int32 int32 = netBuffer.ReadInt32()
		        this.ChunkPortal_ToChunk = int32

		        System.Int32 int322 = netBuffer.ReadInt32()
		        this. = int322
		    endif
            

		    if (local3 == 0)
                goto INSN_184D7B582
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean2

		    INSN_184D7B582:

		    if (local3 == 0)
                goto INSN_184D7B5D1
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_184D7B5D1
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.Rotation_Value = single

		    System.Single single2 = netBuffer.ReadFloat()
		    this. = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    INSN_184D7B5D1:

		    if (local3 == 0)
                goto INSN_184D7B5FA
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_184D7B5FA
            endif
		    ulong local33 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local33, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int323

		    INSN_184D7B5FA:

		    if (local3 == 0)
                goto INSN_184D7B63A
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184D7B63A
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.Translation_Value = single5

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single7

		    INSN_184D7B63A:
		    return


