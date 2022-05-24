Type: Snapshot_jjjcegjeg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_jjjcegjeg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 18 = 18
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_183738516
            endif
		    System.Int32 serverDebugViewData_AiHighPriorityCount = this.ServerDebugViewData_AiHighPriorityCount

		    netBuffer.Write(serverDebugViewData_AiHighPriorityCount) //(Int32 source)

		    INSN_183738516:

		    if (item == 0)
                goto INSN_183738529
            endif
		    System.Int32 serverDebugViewData_BytesReceivedPerSecond = this.ServerDebugViewData_BytesReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_BytesReceivedPerSecond) //(Int32 source)

		    INSN_183738529:

		    if (item == 0)
                goto INSN_18373853C
            endif
		    System.Int32 serverDebugViewData_BytesSentPerSecond = this.ServerDebugViewData_BytesSentPerSecond

		    netBuffer.Write(serverDebugViewData_BytesSentPerSecond) //(Int32 source)

		    INSN_18373853C:

		    if (item == 0)
                goto INSN_183738557
            endif
		    System.Int32 serverDebugViewData_EntitiesDisabled = this.ServerDebugViewData_EntitiesDisabled

		    netBuffer.Write(serverDebugViewData_EntitiesDisabled) //(Int32 source)

		    INSN_183738557:

		    if ( == 0)
                goto INSN_18373856B
            endif
		    System.Int32 serverDebugViewData_EntitiesEnabled = this.ServerDebugViewData_EntitiesEnabled

		    netBuffer.Write(serverDebugViewData_EntitiesEnabled) //(Int32 source)

		    INSN_18373856B:

		    if ( == 0)
                goto INSN_18373857F
            endif
		    System.Int32 serverDebugViewData_Fps = this.ServerDebugViewData_Fps

		    netBuffer.Write(serverDebugViewData_Fps) //(Int32 source)

		    INSN_18373857F:

		    if ( == 0)
                goto INSN_183738593
            endif
		    System.Int32 serverDebugViewData_FrameCounter = this.ServerDebugViewData_FrameCounter

		    netBuffer.Write(serverDebugViewData_FrameCounter) //(Int32 source)

		    INSN_183738593:

		    if ( == 0)
                goto INSN_1837385A9
            endif
		    System.Single serverDebugViewData_FrameTimeMs = this.ServerDebugViewData_FrameTimeMs

		    netBuffer.Write(serverDebugViewData_FrameTimeMs) //(Single source)

		    INSN_1837385A9:

		    if ( == 0)
                goto INSN_1837385BD
            endif
		    System.Int32 serverDebugViewData_MessagesMaxBytesReceivedPerSecond = this.ServerDebugViewData_MessagesMaxBytesReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesMaxBytesReceivedPerSecond) //(Int32 source)

		    INSN_1837385BD:

		    if ( == 0)
                goto INSN_1837385D1
            endif
		    System.Int32 serverDebugViewData_MessagesMaxBytesSentPerSecond = this.ServerDebugViewData_MessagesMaxBytesSentPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesMaxBytesSentPerSecond) //(Int32 source)

		    INSN_1837385D1:

		    if ( == 0)
                goto INSN_1837385E5
            endif
		    System.Int32 serverDebugViewData_MessagesReceivedPerSecond = this.ServerDebugViewData_MessagesReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesReceivedPerSecond) //(Int32 source)

		    INSN_1837385E5:

		    if ( == 0)
                goto INSN_1837385F9
            endif
		    System.Int32 serverDebugViewData_MessagesSentPerSecond = this.ServerDebugViewData_MessagesSentPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesSentPerSecond) //(Int32 source)

		    INSN_1837385F9:

		    if ( == 0)
                goto INSN_18373860D
            endif
		    System.Int32 serverDebugViewData_NetworkedEntities = this.ServerDebugViewData_NetworkedEntities

		    netBuffer.Write(serverDebugViewData_NetworkedEntities) //(Int32 source)

		    INSN_18373860D:

		    if ( == 0)
                goto INSN_183738623
            endif

		    netBuffer.Write(serverDebugViewData_FrameTimeMs) //(Double source)

		    INSN_183738623:

		    if ( == 0)
                goto INSN_183738637
            endif
		    System.Int32 serverDebugViewData_PacketsReceivedPerSecond = this.ServerDebugViewData_PacketsReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_PacketsReceivedPerSecond) //(Int32 source)

		    INSN_183738637:

		    if ( == 0)
                goto INSN_18373864B
            endif
		    System.Int32 serverDebugViewData_PacketsSentPerSecond = this.ServerDebugViewData_PacketsSentPerSecond

		    netBuffer.Write(serverDebugViewData_PacketsSentPerSecond) //(Int32 source)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_jjjcegjeg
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

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    System.Boolean boolean17 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Int32 int32 = netBuffer.ReadInt32()
		        this.ServerDebugViewData_AiEnabledCount = int32
		    endif
            

		    if (boolean2 == False)
                goto INSN_18373804D
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_AiHighPriorityCount = int322

		    INSN_18373804D:

		    if (boolean3 == False)
                goto INSN_183738064
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_BytesReceivedPerSecond = int323

		    INSN_183738064:

		    if (boolean4 == False)
                goto INSN_18373807B
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_BytesSentPerSecond = int324

		    INSN_18373807B:

		    if (boolean5 == False)
                goto INSN_183738095
            endif

		    System.Int32 int325 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_EntitiesDisabled = int325

		    INSN_183738095:

		    if (boolean6 == False)
                goto INSN_1837380AF
            endif

		    System.Int32 int326 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_EntitiesEnabled = int326

		    INSN_1837380AF:

		    if ( == 0)
                goto INSN_1837380C6
            endif

		    System.Int32 int327 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_Fps = int327

		    INSN_1837380C6:

		    if ( == 0)
                goto INSN_1837380DA
            endif

		    System.Int32 int328 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_FrameCounter = int328

		    INSN_1837380DA:

		    if ( == 0)
                goto INSN_1837380F0
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.ServerDebugViewData_FrameTimeMs = single

		    INSN_1837380F0:

		    if ( == 0)
                goto INSN_183738104
            endif

		    System.Int32 int329 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesMaxBytesReceivedPerSecond = int329

		    INSN_183738104:

		    if ( == 0)
                goto INSN_183738118
            endif

		    System.Int32 int3210 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesMaxBytesSentPerSecond = int3210

		    INSN_183738118:

		    if ( == 0)
                goto INSN_18373812C
            endif

		    System.Int32 int3211 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesReceivedPerSecond = int3211

		    INSN_18373812C:

		    if ( == 0)
                goto INSN_183738140
            endif

		    System.Int32 int3212 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesSentPerSecond = int3212

		    INSN_183738140:

		    if ( == 0)
                goto INSN_183738154
            endif

		    System.Int32 int3213 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_NetworkedEntities = int3213

		    INSN_183738154:

		    if ( == 0)
                goto INSN_18373816A
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18373816A:

		    if ( == 0)
                goto INSN_18373817E
            endif

		    System.Int32 int3214 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_PacketsReceivedPerSecond = int3214

		    INSN_18373817E:

		    if ( == 0)
                goto INSN_183738192
            endif

		    System.Int32 int3215 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_PacketsSentPerSecond = int3215
		endif
        
		return


