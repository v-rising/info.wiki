Type: HailMessageStruct_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.HailMessageStruct_Client
	static System.Void FromConnectData(Stunlock.Network.ClientConnectData& connectData, ProjectM.HailMessageStruct_Client& hailData)
		System.Int32 version = connectData.Version
		hailData.Version = version
		System.UInt64 platformId = connectData.PlatformId
		hailData.PlatformId = platformId
		System.Byte[] sessionTicket = connectData.SessionTicket
		hailData.SessionTicket = sessionTicket
		System.String password = connectData.Password
		hailData.Password = password



	Generated Pseudocode:

	Declaring Type: ProjectM.HailMessageStruct_Client
	static System.Void Serialize(Stunlock.Network.NetBufferOut& netBufferOut, ProjectM.HailMessageStruct_Client& hailData)
		ulong local3 = 0

		netBufferOut.Write(local3) //(Byte source)
		System.Int32 version = hailData.Version

		netBufferOut.Write(version) //(Int32 source)

		netBufferOut.Write()
		System.Byte[] sessionTicket = hailData.SessionTicket
		ulong local8 = 0

		if (sessionTicket != 0)
		    System.Int32 length = sessionTicket.Length
		else
		endif
        

		netBufferOut.Write(local8) //(UInt16 source)
		System.Byte[] sessionTicket2 = hailData.SessionTicket

		if (sessionTicket2 == 0)
            goto INSN_181F9EA79
        endif
		System.Int32 length2 = sessionTicket2.Length

		..ctor(length2) //(T value)

		INSN_181F9EA79:
		System.Boolean local13 = local8 < local8

		if (local8 == local13)
            goto INSN_181F9EAAE
        endif
		System.Byte[] sessionTicket3 = hailData.SessionTicket
		System.Byte local16 = sessionTicket3[local8]

		netBufferOut.Write(local16) //(Byte source)
		local8 += 1

		INSN_181F9EAAE:
		System.String password = hailData.Password
		System.Int32 2 = 2

		netBufferOut.Write(password, 2) //(String source, Allocator tempAllocator)
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HailMessageStruct_Client
	static System.Boolean Deserialize(Stunlock.Network.NetBufferIn& netBufferIn, ProjectM.HailMessageStruct_Client& hailData)
		ulong local3 = 0
		hailData.PlatformId = local3
		hailData.SessionTicket = local3
		hailData.Password = local3
		hailData.Version = local3

		System.Byte byte = netBufferIn.ReadByte()

		if (byte == constant1)

		    System.Int32 int32 = netBufferIn.ReadInt32()
		    hailData.Version = int32

		    System.UInt64 uInt64 = netBufferIn.ReadUInt64()
		    hailData.PlatformId = uInt64

		    System.UInt16 uInt16 = netBufferIn.ReadUInt16()

		    if (uInt16 != constant2)

		        System.Byte[] byteArray = netBufferIn.ReadBytes(uInt16) //(Int32 numberOfBytes)
		        hailData.SessionTicket = byteArray
		    endif
            
		    System.Int32 2 = 2

		    System.String string = netBufferIn.ReadString(2) //(Allocator tempAllocator)
		    hailData.Password = string
		    return True

		    UnityEngine.Debug.LogException()
		    ulong local17 = 0
		    return local17
		endif
        

		System.Int32 position = netBufferIn.Position

		System.Int32 lengthBits = netBufferIn.LengthBits

		System.String string2 = System.String.Format()
		System.Exception exception = new System.Exception()

		exception..ctor(string2) //(String message)


