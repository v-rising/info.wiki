Type: ReplayHeaders


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Void Serialize(ProjectM.Replays.ReplayHeaders/V1 header, Stunlock.Network.NetBufferOut& netBuffer)
		System.Guid headerVersionGuid = ProjectM.Replays.ReplayHeaders/V1.HeaderVersionGuid
		ulong local3 = 0
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.op_Equality(headerVersionGuid, empty) //(Guid a, Guid b)

		if (boolean == False)

		    System.Byte[] byteArray = .ToByteArray()

		    ..ctor()

		    netBuffer.Write(local3) //(Byte source)

		    netBuffer.Write(local3) //(NativeArray`1 source)
		else
		    ulong local12 = 0

		    netBuffer.Write(local12) //(Byte source)
		endif
        
		System.Int32 1 = 1

		netBuffer.Write(1) //(Int32 source)

		header.Serialize(netBuffer) //(NetBufferOut& netBuffer)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Boolean Deserialize(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Replays.ReplayHeaders/V1& header)
		ulong local2 = 0

		System.Byte byte = netBuffer.ReadByte()

		if (byte == constant10)
		    ulong local5 = 0
		    header.GameplayVersion = local5
		    header.CompletelyRecorded = local5
		    header.HailMessage = local5
		    header.HailMessage.m_Length = local5
		    header.HailMessagePositionBits = local5
		    return local5
		endif
        

		..ctor()
		ulong local7 = 0

		netBuffer.ReadBytes(local2, local7, byte) //(NativeArray`1 into, Int32 offset, Int32 numberOfBytes)

		System.Byte[] byteArray = .ToArray()
		ulong local10 = 0

		..ctor(byteArray) //(Byte[] b)
		System.Guid headerVersionGuid = ProjectM.Replays.ReplayHeaders/V1.HeaderVersionGuid

		System.Boolean boolean = System.Guid.op_Inequality(local10, headerVersionGuid) //(Guid a, Guid b)

		if (boolean == False)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    if (int32 == 1)

		        System.Boolean boolean2 = ProjectM.Replays.ReplayHeaders/V1.TryDeserialize(netBuffer, header) //(NetBufferIn& netBuffer, V1& header)
		        return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Boolean TryReadGuid(Stunlock.Network.NetBufferIn& netBuffer, System.Guid& guid)
		ulong local2 = 0

		System.Byte byte = netBuffer.ReadByte()

		if (byte == constant6)
		    System.Guid empty = System.Guid.Empty
		    ulong local6 = 0
		    guid._a = empty
		    return local6
		endif
        

		..ctor()
		ulong local8 = 0

		netBuffer.ReadBytes(local2, local8, byte) //(NativeArray`1 into, Int32 offset, Int32 numberOfBytes)

		System.Byte[] byteArray = .ToArray()
		ulong local11 = 0

		..ctor(byteArray) //(Byte[] b)
		guid._a = local11
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Void WriteGuid(Stunlock.Network.NetBufferOut& netBuffer, System.Guid guid)
		ulong local2 = 0
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.op_Equality()

		if (boolean == False)

		    System.Byte[] byteArray = guid.ToByteArray()

		    ..ctor()

		    netBuffer.Write(local2) //(Byte source)

		    netBuffer.Write(local2) //(NativeArray`1 source)
		    return
		endif
        
		ulong local12 = 0

		netBuffer.Write(local12) //(Byte source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static ProjectM.Replays.ReplayHeaders/V1 CreateInitialReplayHeader()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Void WriteReplayHeader(System.IO.BinaryWriter replayWriter, ProjectM.Replays.ReplayHeaders/V1 replayHeader)

		..ctor()

		..ctor()
		System.Guid headerVersionGuid = ProjectM.Replays.ReplayHeaders/V1.HeaderVersionGuid
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.op_Equality()

		if (boolean == False)

		    System.Byte[] byteArray = .ToByteArray()

		    ..ctor()

		    .Write(byteArray) //(Byte source)

		    .Write()
		else
		    ulong local17 = 0

		    .Write(local17) //(Byte source)
		endif
        
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		.Serialize()

		replayWriter.Write(1) //(Int32 value)

		System.Byte[] byteArray2 = replayWriter.ToArray()
		ulong local21 = 0

		replayWriter.Write(byteArray2, local21, 1024) //(Byte[] buffer, Int32 index, Int32 count)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Boolean TryReadHeader(System.String replayFullPath, ProjectM.Replays.ReplayHeaders/V1& replayHeader)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		replayHeader.GameplayVersion = local3
		replayHeader.CompletelyRecorded = local3
		replayHeader.HailMessage = local3
		replayHeader.HailMessage.m_Length = local3
		replayHeader.HailMessagePositionBits = local3

		System.Boolean boolean = System.IO.File.Exists(replayFullPath) //(String path)

		if (boolean != False)
		    System.Int32 3 = 3

		    System.IO.FileStream fileStream = System.IO.File.Open(replayFullPath, 3) //(String path, FileMode mode)
		    System.IO.BinaryReader binaryReader = new System.IO.BinaryReader()

		    binaryReader..ctor(fileStream) //(Stream input)
		    ulong local10 = 0

		    System.Int32 int32 = binaryReader.ReadInt32()
		    int32 += 7

		    if (int32 > 1024)
                goto INSN_181BA2345
            endif
		    System.Int64 local12 = 1024
		    System.Byte[] local13 = new System.Byte[1024]
		    System.Int64 local15 = 1024
		    ulong local16 = 0

		    System.Int32 int322 = binaryReader.Read(local13, local16, local15) //(Byte[] buffer, Int32 index, Int32 count)

		    ..ctor()
		    ulong local19 = 0

		    ..ctor(local10, int32, local19) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		    System.Boolean boolean2 = ProjectM.Replays.ReplayHeaders.Deserialize(local10, replayHeader) //(NetBufferIn& netBuffer, V1& header)

		    if (boolean2 != False)
		        System.Int64 local24 = 1
		    else

		        UnityEngine.Debug.LogError("Could not read header in replay file '{fullReplayFileName}'!") //(Object message)
		        System.Int64 local28 = 1
		    endif
            
		    ulong local29 = 0

		    if (binaryReader == 0)
                goto INSN_181BA227D
            endif

		    if (local29 >= local30)
                goto INSN_181BA2266
            endif
		    local29 += local29
		    local29 += 1

		    INSN_181BA2266:
		      = local29.

		    INSN_181BA227D:

		    if (constant32 != 0)
                goto INSN_181BA23CA
            endif
		    binaryReader += binaryReader
		    local29 += 312
		    local29 += constant35

		    if (local28 == 0)
                goto INSN_181BA22B2
            endif
		    System.UInt32 local32 = local28 - 1

		    if ( != 89)
                goto INSN_181BA22B2
            endif

		    INSN_181BA22B2:

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		else
		    ulong local37 = 0
		endif
        
		return local37

		INSN_181BA2345:

		System.String string2 = System.String.Format("Replay header is corrupt. Header bytes length: {0}", local38) //(String format, Object arg0)
		System.Exception exception = new System.Exception()

		exception..ctor(string2) //(String message)
		throw new System.NullReferenceException()

		INSN_181BA23CA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ReplayHeaders
	static System.Boolean TryReadHeader(System.IO.BinaryReader replayReader, ProjectM.Replays.ReplayHeaders/V1& replayHeader)
		ulong local2 = 0

		System.Int32 int32 = replayReader.ReadInt32()

		if (replayReader <= 1024)
		    System.Byte[] local4 = new System.Byte[1024]
		    ulong local5 = 0

		    System.Int32 int322 = replayReader.Read(local4, local5, 1024) //(Byte[] buffer, Int32 index, Int32 count)

		    ..ctor()
		    ulong local8 = 0

		    ..ctor(local2, int32, local8) //(NativeArray`1 buffer, Int32 bitsToRead, Int32 readPosition)

		    System.Boolean boolean = ProjectM.Replays.ReplayHeaders.Deserialize(local2, replayHeader) //(NetBufferIn& netBuffer, V1& header)
		    return boolean
		    throw new System.NullReferenceException()
		endif
        

		System.String string = System.String.Format()
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)


