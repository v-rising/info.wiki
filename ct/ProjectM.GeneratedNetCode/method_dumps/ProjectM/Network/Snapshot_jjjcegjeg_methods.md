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
                goto INSN_184ECC016
            endif
		    System.Int32 serverDebugViewData_AiHighPriorityCount = this.ServerDebugViewData_AiHighPriorityCount

		    netBuffer.Write(serverDebugViewData_AiHighPriorityCount) //(Int32 source)

		    INSN_184ECC016:

		    if (item == 0)
                goto INSN_184ECC029
            endif
		    System.Int32 serverDebugViewData_BytesReceivedPerSecond = this.ServerDebugViewData_BytesReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_BytesReceivedPerSecond) //(Int32 source)

		    INSN_184ECC029:

		    if (item == 0)
                goto INSN_184ECC03C
            endif
		    System.Int32 serverDebugViewData_BytesSentPerSecond = this.ServerDebugViewData_BytesSentPerSecond

		    netBuffer.Write(serverDebugViewData_BytesSentPerSecond) //(Int32 source)

		    INSN_184ECC03C:

		    if (item == 0)
                goto INSN_184ECC057
            endif
		    System.Int32 serverDebugViewData_EntitiesDisabled = this.ServerDebugViewData_EntitiesDisabled

		    netBuffer.Write(serverDebugViewData_EntitiesDisabled) //(Int32 source)

		    INSN_184ECC057:

		    if ( == 0)
                goto INSN_184ECC06B
            endif
		    System.Int32 serverDebugViewData_EntitiesEnabled = this.ServerDebugViewData_EntitiesEnabled

		    netBuffer.Write(serverDebugViewData_EntitiesEnabled) //(Int32 source)

		    INSN_184ECC06B:

		    if ( == 0)
                goto INSN_184ECC07F
            endif
		    System.Int32 serverDebugViewData_Fps = this.ServerDebugViewData_Fps

		    netBuffer.Write(serverDebugViewData_Fps) //(Int32 source)

		    INSN_184ECC07F:

		    if ( == 0)
                goto INSN_184ECC093
            endif
		    System.Int32 serverDebugViewData_FrameCounter = this.ServerDebugViewData_FrameCounter

		    netBuffer.Write(serverDebugViewData_FrameCounter) //(Int32 source)

		    INSN_184ECC093:

		    if ( == 0)
                goto INSN_184ECC0A9
            endif
		    System.Single serverDebugViewData_FrameTimeMs = this.ServerDebugViewData_FrameTimeMs

		    netBuffer.Write(serverDebugViewData_FrameTimeMs) //(Single source)

		    INSN_184ECC0A9:

		    if ( == 0)
                goto INSN_184ECC0BD
            endif
		    System.Int32 serverDebugViewData_MessagesMaxBytesReceivedPerSecond = this.ServerDebugViewData_MessagesMaxBytesReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesMaxBytesReceivedPerSecond) //(Int32 source)

		    INSN_184ECC0BD:

		    if ( == 0)
                goto INSN_184ECC0D1
            endif
		    System.Int32 serverDebugViewData_MessagesMaxBytesSentPerSecond = this.ServerDebugViewData_MessagesMaxBytesSentPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesMaxBytesSentPerSecond) //(Int32 source)

		    INSN_184ECC0D1:

		    if ( == 0)
                goto INSN_184ECC0E5
            endif
		    System.Int32 serverDebugViewData_MessagesReceivedPerSecond = this.ServerDebugViewData_MessagesReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesReceivedPerSecond) //(Int32 source)

		    INSN_184ECC0E5:

		    if ( == 0)
                goto INSN_184ECC0F9
            endif
		    System.Int32 serverDebugViewData_MessagesSentPerSecond = this.ServerDebugViewData_MessagesSentPerSecond

		    netBuffer.Write(serverDebugViewData_MessagesSentPerSecond) //(Int32 source)

		    INSN_184ECC0F9:

		    if ( == 0)
                goto INSN_184ECC10D
            endif
		    System.Int32 serverDebugViewData_NetworkedEntities = this.ServerDebugViewData_NetworkedEntities

		    netBuffer.Write(serverDebugViewData_NetworkedEntities) //(Int32 source)

		    INSN_184ECC10D:

		    if ( == 0)
                goto INSN_184ECC123
            endif

		    netBuffer.Write(serverDebugViewData_FrameTimeMs) //(Double source)

		    INSN_184ECC123:

		    if ( == 0)
                goto INSN_184ECC137
            endif
		    System.Int32 serverDebugViewData_PacketsReceivedPerSecond = this.ServerDebugViewData_PacketsReceivedPerSecond

		    netBuffer.Write(serverDebugViewData_PacketsReceivedPerSecond) //(Int32 source)

		    INSN_184ECC137:

		    if ( == 0)
                goto INSN_184ECC14B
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
                goto INSN_184ECBB4D
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_AiHighPriorityCount = int322

		    INSN_184ECBB4D:

		    if (boolean3 == False)
                goto INSN_184ECBB64
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_BytesReceivedPerSecond = int323

		    INSN_184ECBB64:

		    if (boolean4 == False)
                goto INSN_184ECBB7B
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_BytesSentPerSecond = int324

		    INSN_184ECBB7B:

		    if (boolean5 == False)
                goto INSN_184ECBB95
            endif

		    System.Int32 int325 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_EntitiesDisabled = int325

		    INSN_184ECBB95:

		    if (boolean6 == False)
                goto INSN_184ECBBAF
            endif

		    System.Int32 int326 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_EntitiesEnabled = int326

		    INSN_184ECBBAF:

		    if ( == 0)
                goto INSN_184ECBBC6
            endif

		    System.Int32 int327 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_Fps = int327

		    INSN_184ECBBC6:

		    if ( == 0)
                goto INSN_184ECBBDA
            endif

		    System.Int32 int328 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_FrameCounter = int328

		    INSN_184ECBBDA:

		    if ( == 0)
                goto INSN_184ECBBF0
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.ServerDebugViewData_FrameTimeMs = single

		    INSN_184ECBBF0:

		    if ( == 0)
                goto INSN_184ECBC04
            endif

		    System.Int32 int329 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesMaxBytesReceivedPerSecond = int329

		    INSN_184ECBC04:

		    if ( == 0)
                goto INSN_184ECBC18
            endif

		    System.Int32 int3210 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesMaxBytesSentPerSecond = int3210

		    INSN_184ECBC18:

		    if ( == 0)
                goto INSN_184ECBC2C
            endif

		    System.Int32 int3211 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesReceivedPerSecond = int3211

		    INSN_184ECBC2C:

		    if ( == 0)
                goto INSN_184ECBC40
            endif

		    System.Int32 int3212 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_MessagesSentPerSecond = int3212

		    INSN_184ECBC40:

		    if ( == 0)
                goto INSN_184ECBC54
            endif

		    System.Int32 int3213 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_NetworkedEntities = int3213

		    INSN_184ECBC54:

		    if ( == 0)
                goto INSN_184ECBC6A
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184ECBC6A:

		    if ( == 0)
                goto INSN_184ECBC7E
            endif

		    System.Int32 int3214 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_PacketsReceivedPerSecond = int3214

		    INSN_184ECBC7E:

		    if ( == 0)
                goto INSN_184ECBC92
            endif

		    System.Int32 int3215 = netBuffer.ReadInt32()
		    this.ServerDebugViewData_PacketsSentPerSecond = int3215
		endif
        
		return


