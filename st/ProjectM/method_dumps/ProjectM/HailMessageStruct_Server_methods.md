Type: HailMessageStruct_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.HailMessageStruct_Server
	static System.Void Serialize(ProjectM.HailMessageStruct_Server& data, Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0
		ulong local4 = 0

		netBuffer.Write(local4) //(Byte source)
		System.Int32 userIndex = data.UserIndex

		netBuffer.Write(userIndex) //(Int32 source)
		System.Int32 userGeneration = data.UserGeneration

		netBuffer.Write(userGeneration) //(Int32 source)
		System.Int32 1 = 1

		ProjectM.ServerGameBalanceSettings.Serialize()
		Stunlock.Network.ConnectAddress primaryAddress = data.PrimaryAddress
		  = data.
		System.Byte byte0028 = data.PrimaryAddress.Address.bytes.byte0028

		Stunlock.Network.ConnectAddress.Serialize(netBuffer, primaryAddress) //(NetBufferOut& netBuffer, ConnectAddress address)
		Stunlock.Network.ConnectAddress secondaryAddress = data.SecondaryAddress
		  = data.
		System.Byte byte00282 = data.SecondaryAddress.Address.bytes.byte0028

		Stunlock.Network.ConnectAddress.Serialize(netBuffer, secondaryAddress) //(NetBufferOut& netBuffer, ConnectAddress address)

		netBuffer.WriteFixedString512()
		System.UInt16 queryPort = data.QueryPort

		netBuffer.Write(queryPort) //(UInt16 source)

		netBuffer.Write(queryPort) //(Double source)
		System.Guid sessionGuid = data.SessionGuid

		System.Byte[] byteArray = .ToByteArray()
		System.Int32 length = byteArray.Length

		netBuffer.Write(length) //(Byte source)
		ulong local26 = 0
		System.Int32 length2 = byteArray.Length

		if (local26 < length2)
		    System.Byte local29 = byteArray[local26]

		    netBuffer.Write(local29) //(Byte source)
		    local26 += 1
		endif
        
		System.Boolean hasPassword = data.HasPassword

		netBuffer.Write(hasPassword) //(Boolean value)
		System.Boolean shouldCreateCharacter = data.ShouldCreateCharacter

		netBuffer.Write(shouldCreateCharacter) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HailMessageStruct_Server
	static System.Boolean Deserialize(Stunlock.Network.NetBufferIn& netBufferIn, ProjectM.HailMessageStruct_Server& hailData)
		ulong local3 = 0

		System.Byte byte = netBufferIn.ReadByte()

		if (byte == constant4)

		    System.Int32 int32 = netBufferIn.ReadInt32()
		    hailData.UserIndex = int32

		    System.Int32 int322 = netBufferIn.ReadInt32()
		    hailData.UserGeneration = int322
		    System.Int32 1 = 1

		    ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Deserialize()

		    Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.Deserialize()
		    hailData.PrimaryAddress = constant9
		      = connectAddress.
		    hailData. = 
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028
		    hailData.PrimaryAddress.Address.bytes.byte0028 = byte0028

		    Stunlock.Network.ConnectAddress connectAddress2 = Stunlock.Network.ConnectAddress.Deserialize()
		    hailData.SecondaryAddress = constant11
		      = connectAddress2.
		    hailData. = 
		    System.Byte byte00282 = connectAddress2.Address.bytes.byte0028
		    hailData.SecondaryAddress.Address.bytes.byte0028 = byte00282

		    Unity.Collections.FixedString512 fixedString512 = .ReadFixedString512()
		    hailData.Name = constant14
		      = fixedString512.
		    hailData.Name = 
		    System.Byte byte0014 = fixedString512.bytes.offset0016.byte0014
		    hailData.Name = byte0014
		    System.Byte byte00142 = fixedString512.bytes.offset0032.byte0014
		    hailData.Name = byte00142
		    System.Byte byte00143 = fixedString512.bytes.offset0048.byte0014
		    hailData.Name = byte00143
		    System.Byte byte00144 = fixedString512.bytes.offset0064.byte0014
		    hailData.Name = byte00144
		    System.Byte byte00145 = fixedString512.bytes.offset0080.byte0014
		    hailData.Name = byte00145
		    System.Byte byte00146 = fixedString512.bytes.offset0096.byte0014
		    hailData.Name = byte00146

		    if (byte == constant4)

		        System.UInt16 uInt16 = netBufferIn.ReadUInt16()
		        hailData.QueryPort = uInt16

		        System.Double double = netBufferIn.ReadDouble()

		        System.Byte byte2 = netBufferIn.ReadByte()
		        System.Byte[] local35 = new System.Byte[byte2]

		        while (local3 < byte2)

		            System.Byte byte3 = netBufferIn.ReadByte()
		            local3. = byte3
		            local3 += 1
		        endwhile
                
		        ulong local38 = 0

		        ..ctor(local35) //(Byte[] b)
		        hailData.SessionGuid = local38

		        System.Boolean boolean = netBufferIn.ReadBoolean()
		        hailData.HasPassword = boolean

		        System.Boolean boolean2 = netBufferIn.ReadBoolean()
		        hailData.ShouldCreateCharacter = boolean2
		        System.Int64 local44 = 1
		        return local44

		        UnityEngine.Debug.LogException(local3) //(Exception exception)
		        ulong local46 = 0
		        return local46
		    endif
            

		    System.Int32 position = netBufferIn.Position

		    System.Int32 lengthBits = netBufferIn.LengthBits

		    System.String string = System.String.Format()
		    System.Exception exception = new System.Exception()

		    exception..ctor(string) //(String message)
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()


