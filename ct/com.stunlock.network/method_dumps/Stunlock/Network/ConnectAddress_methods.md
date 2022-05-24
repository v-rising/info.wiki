Type: ConnectAddress


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static Stunlock.Network.ConnectAddress get_Invalid()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0
		ulong local1 = 0

		..ctor("") //(String source)
		ulong local3 = 0
		il2cppMethodInfo. = local3
		il2cppMethodInfo. = local1
		il2cppMethodInfo. = local3
		il2cppMethodInfo. = local1
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	System.Boolean get_IsIPv4()

		if (constant1 == 1)
		    return constant1
		endif
        
		System.Boolean local1 = constant1 == 2
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static System.Boolean TryParse(System.String connectURL, Stunlock.Network.ConnectAddress& connectData)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		if ("SteamP2P://" == 0)
		    System.Int32 3 = 3

		    System.Boolean boolean = connectURL.StartsWith("SteamIPv4://", 3) //(String value, StringComparison comparisonType)

		    if (boolean == False)
		        System.Int32 3 = 3

		        System.Boolean boolean2 = connectURL.StartsWith("Lidgren://", 3) //(String value, StringComparison comparisonType)

		        if (boolean2 == False)
		            System.Int32 3 = 3

		            System.Boolean boolean3 = connectURL.StartsWith("SteamP2P://", 3) //(String value, StringComparison comparisonType)

		            if (boolean3 == False)
                        goto INSN_185E50F8E
                    endif

		            System.String string = connectURL.Substring()

		            System.Boolean boolean4 = System.UInt64.TryParse(string, local2) //(String s, UInt64& result)

		            if (boolean4 == False)
                        goto INSN_185E50F8E
                    endif
		            ulong local14 = 0

		            ..ctor("") //(String source)
		            connectData.Protocol = local16
		            connectData. = 0
		            connectData.Address.bytes.byte0028 = 0
		        else

		            System.Boolean boolean5 = Stunlock.Network.ConnectAddress.TryParseIPv4(connectURL, "Lidgren://", 1, connectData) //(String connectURL, String protocolHeader, TransportLayerProtocol protocol, ConnectAddress& connectData)
		        else

		            System.Boolean boolean6 = Stunlock.Network.ConnectAddress.TryParseIPv4(connectURL, "SteamIPv4://", 2, connectData) //(String connectURL, String protocolHeader, TransportLayerProtocol protocol, ConnectAddress& connectData)
		        else
		            ulong local19 = 0
		            connectData.Protocol = local19
		            connectData. = local19
		            connectData. = local19
		            connectData.Address.bytes.byte0020 = local19
		            connectData.Address.bytes.byte0028 = local19
		            connectData.TargetSteamId = local19
		        endif
                
		        return local19
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static System.Boolean TryParseIPv4(System.String connectURL, System.String protocolHeader, Stunlock.Network.TransportLayerProtocol protocol, Stunlock.Network.ConnectAddress& connectData)
		ulong local4 = 0
		System.Int32 constant2 = 58

		System.Int32 int32 = connectURL.IndexOf({'constant2' (constant value of type System.Char)}) //(Char value)
		System.Int32 constant3 = 58

		System.Int32 int322 = connectURL.LastIndexOf({'constant3' (constant value of type System.Char)}) //(Char value)

		if (int322 != -1)

		    if (int32 != int322)
		        System.Int32 local9 = int322 + 1

		        System.String string = connectURL.Substring(local9) //(Int32 startIndex)

		        System.Boolean boolean = System.UInt16.TryParse(string, local4) //(String s, UInt16& result)

		        if (boolean != False)
		            System.Int32 m_stringLength = protocolHeader.m_stringLength
		            int322 -= m_stringLength

		            System.String string2 = connectURL.Substring(m_stringLength, int322) //(Int32 startIndex, Int32 length)
		            ulong local17 = 0

		            ..ctor(protocol, string2, local4, local4) //(TransportLayerProtocol type, String address, UInt16 port, UInt64 targetSteamId)
		            System.Int64 local18 = 1
		            connectData.Protocol = local17
		            connectData. = local17
		            connectData.Address.bytes.byte0028 = local17
		            return local18
		        endif
                
		        ulong local19 = 0
		        connectData.Protocol = local19
		        connectData. = local19
		        connectData. = local19
		        connectData.Address.bytes.byte0020 = local19
		        connectData.Address.bytes.byte0028 = local19
		        connectData.TargetSteamId = local19
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static Stunlock.Network.ConnectAddress CreateSteamIPv4(System.String address, System.UInt16 port)
		ulong local2 = 0
		address. = local2
		address. = local2
		address.m_stringLength = local2
		address. = local2
		address. = local2
		address. = local2

		address..ctor()
		return address



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static Stunlock.Network.ConnectAddress CreateLidgrenIPv4(System.String address, System.UInt16 port)
		ulong local2 = 0
		address. = local2
		address. = local2
		address.m_stringLength = local2
		address. = local2
		address. = local2
		address. = local2

		address..ctor()
		return address



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static Stunlock.Network.ConnectAddress CreateSteamP2P(System.UInt64 steamID)
		ulong local1 = 0
		steamID.m_value = local1
		steamID. = local1
		steamID. = local1
		steamID. = local1
		steamID. = local1
		steamID. = local1
		ulong local2 = 0

		..ctor("") //(String source)
		ulong local4 = 0
		steamID. = local4
		steamID. = local2
		steamID. = il2cppMethodInfo
		steamID. = local2
		return steamID



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	System.Void .ctor(Stunlock.Network.TransportLayerProtocol type, System.String address, System.UInt16 port, System.UInt64 targetSteamId)
		ulong local5 = 0

		..ctor(address) //(String source)
		this.Protocol = type
		this.Address = local5
		this.Port = port
		this. = local5
		this.TargetSteamId = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	System.Void .ctor(Stunlock.Network.TransportLayerProtocol type, Unity.Collections.FixedString32 address, System.UInt16 port, System.UInt64 targetSteamId)
		  = address.
		this.Protocol = type
		this.Address = constant1
		this.Port = port
		this. = 
		this.TargetSteamId = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	System.String ToString()
		ulong local1 = 0

		if (constant9 != 2)

		    if (constant9 != 1)

		        if (constant9 == 4)
		            System.UInt64 targetSteamId = this.TargetSteamId

		            if (targetSteamId != 0)

		                System.String string = System.String.Format("SteamP2P://{0}", targetSteamId) //(String format, Object arg0)
		                return string
		            endif
                    
		            Unity.Collections.FixedString32 address = this.Address
		              = this.

		            [instruction error - managed method being called is null]

		            if (constant9 == 0)
		                Unity.Collections.FixedString32 address2 = this.Address
		                  = this.

		                System.String string2 = .ToString()
		                System.UInt16 port = this.Port

		                System.String string3 = System.String.Format("Lidgren://{0}:{1}", string2, string2) //(String format, Object arg0, Object arg1)
		                return string3
		            endif
                    
		            Unity.Collections.FixedString32 address3 = this.Address
		              = this.

		            [instruction error - managed method being called is null]

		            if (constant9 == 0)
		                Unity.Collections.FixedString32 address4 = this.Address
		                  = this.

		                System.String string4 = .ToString()
		                System.UInt16 port2 = this.Port

		                System.String string5 = System.String.Format("SteamIPv4://{0}:{1}", string4, string4) //(String format, Object arg0, Object arg1)
		                return string5
		            endif
                    
		            return ""



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static System.Boolean op_Equality(Stunlock.Network.ConnectAddress a, Stunlock.Network.ConnectAddress b)

		if (constant2 == constant1)

		    if (constant2 != 1)

		        if (constant2 != 2)

		            if (constant2 != 4)
		                System.Int64 local2 = 1
		                return local2
		            endif
                    
		            System.Boolean local5 = constant2 == constant2
		            return local5
		        endif
                

		        [instruction error - managed method being called is null]

		        if (constant2 == 0)
                    goto INSN_185E511EC
                endif
		        System.Boolean local9 = constant9 == constant2
		        return local9
		    endif
            
		    ulong local10 = 0
		    return local10



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static System.Boolean op_Inequality(Stunlock.Network.ConnectAddress a, Stunlock.Network.ConnectAddress b)
		  = b.
		  = a.

		if (constant5 == constant3)

		    if (constant5 != 1)

		        if (constant5 != 2)

		            if (constant5 != 4)
		                ulong local4 = 0
		                return local4
		            endif
                    
		            System.Boolean local7 = constant5 != constant5
		            return local7
		        endif
                

		        [instruction error - managed method being called is null]

		        if (constant5 == 0)
                    goto INSN_185E512B5
                endif
		        System.Boolean local9 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x49}" != constant5
		        return local9
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		          = this.
		        System.Byte byte0028 = this.Address.bytes.byte0028
		        local5 = obj
		        local6 = obj
		        local7 = obj
		        local8 = obj

		        if (local8 == )

		            if (local8 != 1)

		                if (local8 != 2)

		                    if (local8 != 4)
		                        return True
		                    endif
                            
		                    local9 = obj
		                    System.Boolean local10 = local8 == 
		                    return local10
		                endif
                        

		                [instruction error - managed method being called is null]

		                if (local8 == 0)
                            goto INSN_185E50776
                        endif
		                System.Boolean local12 =  == constant20
		                return local12
		            endif
                    
		            ulong local13 = 0
		            return local13



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer, Stunlock.Network.ConnectAddress address)
		  = address.

		netBuffer.Write()
		  = address.

		if (constant3 <= 1)
		      = address.

		    System.String string = .ToString()
		    ulong local9 = 0

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		    if (isNullOrEmpty == False)

		        System.Boolean boolean = System.Net.IPAddress.TryParse(string, local9) //(String ipString, IPAddress& address)

		        if (boolean != False)

		            System.Byte[] addressBytes = string.GetAddressBytes()
		            System.Int32 length = addressBytes.Length
		            System.Byte local16 = addressBytes[0]
		            System.Byte local18 = addressBytes[0]
		            local18 += local16
		            System.Byte local19 = addressBytes[0]
		            local18 += local19
		            System.Byte local20 = addressBytes[0]
		            local18 += local20
		        else
		            ulong local21 = 0
		            ulong local22 = 0
		        endif
                

		        netBuffer.Write(local21) //(Boolean value)

		        if (local21 != 0)
                    goto INSN_185E50970
                endif
		        ulong local24 = 0
		          = address.

		        System.Int32 uTF8MaxLengthInBytes = Unity.Collections.FixedString32.UTF8MaxLengthInBytes

		        netBuffer.WriteFixedString(local21, local24, uTF8MaxLengthInBytes) //(Byte* firstByteInBuffer, Int32 utf8ByteCount, Int32 maxByteCount)

		        INSN_185E50970:
		        System.Int32 m_bitLength = netBuffer.m_bitLength
		        ulong local29 = 0
		        m_bitLength += 32

		        System.Boolean boolean2 = netBuffer.BufferOverflowCheck(m_bitLength) //(Int32 numberOfBits)

		        if (boolean2 != False)
                    goto INSN_185E509AD
                endif
		        System.Int32 m_bitLength2 = netBuffer.m_bitLength
		        System.Int64 local32 = 32

		        System.Int32 int32 = Stunlock.Network.NetBitWriter.WriteUInt32(local22, local32, local29, m_bitLength2) //(UInt32 source, Int32 numberOfBits, NativeArray`1 destination, Int32 destinationBitOffset)

		        INSN_185E509AD:

		        netBuffer.Write(local32) //(UInt16 source)
		        return
		    endif
            

		    if (constant3 != 4)
                goto INSN_185E509D1
            endif
		    System.Int32 m_bitLength3 = netBuffer.m_bitLength
		    m_bitLength3 += 64

		    System.Boolean boolean3 = netBuffer.BufferOverflowCheck(m_bitLength3) //(Int32 numberOfBits)

		    if (boolean3 != False)
                goto INSN_185E509D1
            endif

		    System.Int32 int322 = Stunlock.Network.NetBitWriter.WriteUInt64()
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.ConnectAddress
	static Stunlock.Network.ConnectAddress Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = il2cppMethodInfo.ReadByte()
		System.Byte local3 = byte - 1

		if (local3 <= constant2)

		    System.Boolean boolean = il2cppMethodInfo.ReadBoolean()
		    ulong local6 = 0

		    if (boolean == False)
		        ulong local8 = 0

		        [instruction error - managed method being called is null]

		        il2cppMethodInfo.ReadFixedString()

		        [instruction error - managed method being called is null]
		    else
		        System.Int32 32 = 32

		        System.UInt32 uInt32 = Stunlock.Network.NetBitWriter.ReadUInt32()
		        il2cppMethodInfo. = il2cppMethodInfo

		        System.String string = Stunlock.Network.IPUtility.IpToString(uInt32) //(UInt32 unIP)

		        Unity.Collections.FixedString32 fixedString32 = Unity.Collections.FixedString32.op_Implicit()
		          = fixedString32.
		    endif
            
		    System.Int32 16 = 16

		    System.UInt16 uInt16 = Stunlock.Network.NetBitWriter.ReadUInt16()
		    il2cppMethodInfo. = uInt32
		    netBuffer.m_data = constant7
		else

		    if (byte == constant9)
		        System.Int32 32 = 32

		        System.UInt32 uInt322 = Stunlock.Network.NetBitWriter.ReadUInt32()
		         += 32
		        il2cppMethodInfo. = 
		        System.Int32 32 = 32

		        System.UInt32 uInt323 = Stunlock.Network.NetBitWriter.ReadUInt32()
		        il2cppMethodInfo. = il2cppMethodInfo
		        ulong local22 = 0

		        ..ctor("") //(String source)
		    else
		        ulong local25 = 0

		        ..ctor("") //(String source)
		    endif
            
		    netBuffer.m_data = 
		endif
        
		netBuffer.m_bitLength = 
		netBuffer. = 
		return netBuffer


