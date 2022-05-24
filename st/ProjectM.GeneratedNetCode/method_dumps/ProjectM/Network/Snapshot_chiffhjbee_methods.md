Type: Snapshot_chiffhjbee


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_chiffhjbee
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 1 = 1

		    [instruction error - managed method being called is null]
		    System.Int32 2 = 2

		    [instruction error - managed method being called is null]
		    System.Int32 3 = 3

		    [instruction error - managed method being called is null]
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_182A2D29A
            endif
		    System.Int32 serverDebugLogs_ExceptionCount = this.ServerDebugLogs_ExceptionCount

		    netBuffer.Write(serverDebugLogs_ExceptionCount) //(Int32 source)

		    INSN_182A2D29A:

		    if (item == 0)
                goto INSN_182A2D2AD
            endif
		    System.Int32 serverDebugLogs_LogCount = this.ServerDebugLogs_LogCount

		    netBuffer.Write(serverDebugLogs_LogCount) //(Int32 source)

		    INSN_182A2D2AD:

		    if (item == 0)
                goto INSN_182A2D2C0
            endif
		    System.Int32 serverDebugLogs_WarningCount = this.ServerDebugLogs_WarningCount

		    netBuffer.Write(serverDebugLogs_WarningCount) //(Int32 source)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_chiffhjbee
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Int32 int32 = netBuffer.ReadInt32()
		        this.ServerDebugLogs_ErrorCount = int32
		    endif
            

		    if (boolean2 == False)
                goto INSN_182A2D09E
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()
		    this.ServerDebugLogs_ExceptionCount = int322

		    INSN_182A2D09E:

		    if (boolean3 == False)
                goto INSN_182A2D0B5
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.ServerDebugLogs_LogCount = int323

		    INSN_182A2D0B5:

		    if (boolean4 == False)
                goto INSN_182A2D0CC
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.ServerDebugLogs_WarningCount = int324
		endif
        
		return


