Type: NetUtility


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Net.IPAddress GetCachedBroadcastAddress()
		ulong local0 = 0

		System.Net.IPAddress broadcastAddress = Lidgren.Network.NetUtility.GetBroadcastAddress()
		 += 8
		Lidgren.Network.NetUtility.IsMono = broadcastAddress
		System.Net.IPAddress s_broadcastAddress = Lidgren.Network.NetUtility.s_broadcastAddress
		return s_broadcastAddress
		System.Net.IPAddress s_broadcastAddress2 = Lidgren.Network.NetUtility.s_broadcastAddress
		return s_broadcastAddress2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Net.IPAddress Resolve(System.String ipOrHost)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(ipOrHost) //(String value)

		if (isNullOrEmpty == False)

		    System.String string = ipOrHost.Trim()

		    System.Boolean boolean = System.Net.IPAddress.TryParse()

		    if (boolean == False)

		        System.Net.IPAddress[] hostAddresses = System.Net.Dns.GetHostAddresses(string) //(String hostNameOrAddress)

		        if (hostAddresses != 0)
		            ulong local12 = 0

		            if (local12 >= hostAddresses.Length)
                        goto INSN_184582C71
                    endif
		            System.Net.IPAddress iPAddress = hostAddresses[local12]
		            System.Net.Sockets.AddressFamily m_Family = iPAddress.m_Family

		            if (m_Family != 2)

		                if (m_Family != 23)
		                    local12 += 1
		                endwhile
                        
		                goto INSN_184582D3E
                        

		                INSN_184582C71:
		            else

		                [instruction error - managed method being called is null]

		                if (local3 != 0x2AF9)
                            goto INSN_184582D44
                        endif
		                ulong local17 = 0
		            endif
                    
		            return local17
		        endif
                
		          = local2.

		        if (string != 2)

		            if (string == 23)
		            endif
                    
		            System.ArgumentException argumentException = new System.ArgumentException()

		            argumentException..ctor("Supplied string must not be empty", "ipOrHost") //(String message, String paramName)
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()

		            INSN_184582D3E:
		            throw new System.NullReferenceException()

		            INSN_184582D44:
		        endif
                
		        System.ArgumentException argumentException2 = new System.ArgumentException()

		        argumentException2..ctor("This method will not currently resolve other than IPv4 or IPv6 addresses") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.String ToHexString(System.Int64 data)
		ulong local1 = 0

		System.Byte[] bytes = System.BitConverter.GetBytes(data) //(Int64 value)
		System.Int32 length = bytes.Length
		System.Char[] local4 = new System.Char[local1]
		ulong local5 = 0

		if (length > 0)
		    System.Int32 48 = 48
		    System.Int32 0 = 0
		    System.Byte local6 = bytes[local5]
		     += local6
		    local4[0] = 48
		    System.Int32 1 = 1
		    local5 += 1
		     += local6
		    local5 += 2
		    local4[0] = 48
		endif
        
		ulong local10 = 0

		System.String string = local10.CreateString(local4) //(Char[] val)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.String ToHexString(System.Byte[] data)
		System.Int32 length = data.Length
		System.Char[] local2 = new System.Char[il2cppMethodInfo]
		ulong local3 = 0

		if (length > 0)
		    System.Int32 48 = 48
		    System.Int32 0 = 0
		    System.Byte local4 = data[local3]
		     += local4
		    local2[0] = 48
		    System.Int32 1 = 1
		    local3 += 1
		     += local4
		    local3 += 2
		    local2[0] = 48
		endif
        
		ulong local8 = 0

		System.String string = local8.CreateString(local2) //(Char[] val)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.String ToHexString(System.Byte[] data, System.Int32 offset, System.Int32 length)
		System.Char[] local3 = new System.Char[offset]

		if (length > 0)
		    ulong local4 = 0
		    System.Int32 48 = 48
		    System.Byte local5 = data[offset]
		     += local5
		    local3[0] = 48
		    System.Byte local7 = data[offset]
		    System.Int32 1 = 1
		    offset += 1
		     += local7
		    local4 += 2
		    local3[0] = 48
		    offset -= offset
		endwhile
        
		goto INSN_18458309C
        
		ulong local10 = 0

		System.String string = local10.CreateString(local3) //(Char[] val)
		return string

		INSN_18458309C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Int32 BitsToHoldUInt(System.UInt32 value)
		 += 1
		return 1



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Int32 BitsToHoldUInt64(System.UInt64 value)
		 += 1
		return 1



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Int32 BytesToHoldBits(System.Int32 numBits)
		 += il2cppMethodInfo
		return 



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Int32 RelativeSequenceNumber(System.Int32 nr, System.Int32 expected)
		nr -= expected
		nr += 1536
		nr += 1
		return 



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Int32 GetWindowSize(Lidgren.Network.NetDeliveryMethod method)

		if (method > constant1)
		    System.Int64 local1 = 64
		    return local1
		endif
        

		if (method != constant2)
            goto INSN_184582A88
        endif
		ulong local2 = 0
		return local2

		INSN_184582A88:

		if (method <= constant3)
            goto INSN_184582A9C
        endif
		System.Int64 local4 = 64

		INSN_184582A9C:
		return local4



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Void SortMembersList(System.Reflection.MemberInfo[] list)
		System.Int64 local1 = 1
		System.Int32 length = list.Length

		if (local1 < length)
		    local1 += 1
		endif
        

		if (local1 <= 0)
            goto INSN_184582F33
        endif
		System.UInt32 local3 = local1 - 1

		while (local3 < list.Length)
		    System.Reflection.MemberInfo memberInfo = list[local3]
		    local3 -= local1
		    System.Reflection.MemberInfo memberInfo2 = list[local3]

		    System.String name = memberInfo2.Name

		    System.String name2 = memberInfo.Name
		    System.Int32 2 = 2

		    System.Int32 int32 = System.String.Compare(name, name2, 2) //(String strA, String strB, StringComparison comparisonType)

		    if (int32 > 0)
		        System.Reflection.MemberInfo memberInfo3 = list[local3]
		        throw new System.IndexOutOfRangeException()

		        if (local3 < local1)
		        endif
                
		        throw new System.IndexOutOfRangeException()
		        local3 += 1
		    endwhile
            
		      = local13 * local1
		     += constant11

		    INSN_184582F33:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static Lidgren.Network.NetDeliveryMethod GetDeliveryMethod(Lidgren.Network.NetMessageType mtp)

		if (mtp < constant1)

		    if (mtp < constant2)

		        if (mtp < constant3)
		             += 1
		            return 
		        endif
                
		        return 34
		    endif
            
		    return 35
		endif
        
		return 67



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Byte[] ComputeSHAHash(System.Byte[] bytes)
		System.Int32 length = bytes.Length
		System.Security.Cryptography.SHA256 s_sha = Lidgren.Network.NetUtility.s_sha
		ulong local4 = 0

		System.Byte[] byteArray = s_sha.ComputeHash(bytes, local4, length) //(Byte[] buffer, Int32 offset, Int32 count)
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Net.IPEndPoint MapToIPv6(System.Net.IPEndPoint endPoint)

		System.Net.Sockets.AddressFamily addressFamily = endPoint.AddressFamily

		if (addressFamily != 2)
		    return endPoint
		endif
        
		System.Net.IPAddress m_Address = endPoint.m_Address

		System.Net.IPAddress iPAddress = m_Address.MapToIPv6()
		System.Int32 m_Port = endPoint.m_Port
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor(iPAddress, m_Port) //(IPAddress address, Int32 port)
		return iPEndPoint
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.UInt64 GetPlatformSeed(System.Int32 seedInc)
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0

		[instruction error - managed method being called is null]
		 += seedInc
		return Stopwatch



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Net.NetworkInformation.NetworkInterface GetNetworkInterface()
		ulong local1 = 0
		ulong local2 = 0

		System.Net.NetworkInformation.IPGlobalProperties iPGlobalProperties = System.Net.NetworkInformation.IPGlobalProperties.GetIPGlobalProperties()

		if (iPGlobalProperties != 0)
		    ulong local4 = 0

		    System.Net.NetworkInformation.NetworkInterface[] allNetworkInterfaces = System.Net.NetworkInformation.NetworkInterface.GetAllNetworkInterfaces()

		    if (allNetworkInterfaces != 0)

		        if (local1 < allNetworkInterfaces.Length)
		            System.Net.NetworkInformation.NetworkInterface networkInterface = allNetworkInterfaces[local1]

		            System.Net.NetworkInformation.NetworkInterfaceType networkInterfaceType = networkInterface.NetworkInterfaceType

		            if (networkInterfaceType != 24)

		                System.Net.NetworkInformation.NetworkInterfaceType networkInterfaceType2 = networkInterface.NetworkInterfaceType

		                if (networkInterfaceType2 != 1)
		                    ulong local9 = 0

		                    System.Boolean boolean = networkInterface.Supports(local9) //(NetworkInterfaceComponent networkInterfaceComponent)

		                    if (boolean != False)

		                        System.Net.NetworkInformation.OperationalStatus operationalStatus = networkInterface.OperationalStatus

		                        if (operationalStatus == 1)

		                            System.Net.NetworkInformation.IPInterfaceProperties iPProperties = networkInterface.GetIPProperties()

		                            System.Net.NetworkInformation.UnicastIPAddressInformationCollection unicastAddresses = iPProperties.UnicastAddresses

		                            System.Collections.Generic.IEnumerator`1<System.Net.NetworkInformation.UnicastIPAddressInformation> enumerator = unicastAddresses.GetEnumerator()

		                            if (enumerator == 0)
                                        goto INSN_1845828DD
                                    endif

		                            if (enumerator != 0)
		                            endwhile
                                    
		                            goto INSN_1845829D2
                                    

		                            [instruction error - managed method being called is null]

		                            if (constant37 != 0)

		                                [instruction error - managed method being called is null]
		                                local1 += 1

		                                INSN_1845828DD:
		                                local1 += 1

		                                if (enumerator == 0)
                                            goto INSN_18458293D
                                        endif

		                                INSN_18458293D:

		                                if (local1 != 0)
                                            goto INSN_1845829D8
                                        endif

		                                if (local1 == 0)
                                            goto INSN_184582972
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( != 191)
                                            goto INSN_184582972
                                        endif
		                                return networkInterface

		                                INSN_184582972:

		                                if (local1 == 0)
                                            goto INSN_18458298F
                                        endif
		                                System.Int32 -1 = 4294967295

		                                if ( != 176)
                                            goto INSN_18458298F
                                        endif
		                            endif
                                    
		                            local1 += 1
		                        endif
                                
		                        return local1
		                    endif
                            
		                    ulong local21 = 0
		                    return local21
		                    throw new System.IndexOutOfRangeException()
		                    throw new System.NullReferenceException()

		                    INSN_1845829D2:
		                    throw new System.NullReferenceException()

		                    INSN_1845829D8:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Byte[] GetMacAddressBytes()
		ulong local0 = 0

		System.Net.NetworkInformation.NetworkInterface networkInterface = Lidgren.Network.NetUtility.GetNetworkInterface()

		if (networkInterface != 0)

		    System.Net.NetworkInformation.PhysicalAddress physicalAddress = networkInterface.GetPhysicalAddress()

		    System.Byte[] addressBytes = physicalAddress.GetAddressBytes()
		    return addressBytes
		endif
        
		return networkInterface
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Net.IPAddress GetBroadcastAddress()
		ulong local1 = 0
		ulong local2 = 0

		System.Net.NetworkInformation.NetworkInterface networkInterface = Lidgren.Network.NetUtility.GetNetworkInterface()

		if (networkInterface != 0)

		    System.Net.NetworkInformation.IPInterfaceProperties iPProperties = networkInterface.GetIPProperties()

		    System.Net.NetworkInformation.UnicastIPAddressInformationCollection unicastAddresses = iPProperties.UnicastAddresses

		    System.Collections.Generic.IEnumerator`1<System.Net.NetworkInformation.UnicastIPAddressInformation> enumerator = unicastAddresses.GetEnumerator()

		    if (enumerator == 0)
                goto INSN_18458237E
            endif

		    if (enumerator != 0)
		    endwhile
            
		    goto INSN_1845824DC
            

		    [instruction error - managed method being called is null]

		    if (constant27 != 0)

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.Byte[] addressBytes = .GetAddressBytes()

		        System.Byte[] addressBytes2 = .GetAddressBytes()
		        System.Int32 length = addressBytes.Length

		        if (length != addressBytes2.Length)
                    goto INSN_18458247B
                endif
		        System.Byte[] local14 = new System.Byte[length]
		        System.Int32 length2 = local14.Length

		        if (local1 < length2)
		            System.Byte local16 = addressBytes2[local1]
		            local1. = local16
		            local1 += 1
		        endwhile
                
		        goto INSN_184582476
                
		        System.Net.IPAddress iPAddress = new System.Net.IPAddress()

		        iPAddress..ctor(local14) //(Byte[] address)
		        local1 += 1

		        INSN_18458237E:
		        local1 += 1

		        if (enumerator == 0)
                    goto INSN_1845823C5
                endif

		        INSN_1845823C5:

		        if (constant42 != 0)
                    goto INSN_1845824E2
                endif

		        if (local1 == 0)
                    goto INSN_1845823F5
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 204)
                    goto INSN_1845823F5
                endif
		        return iPAddress

		        INSN_1845823F5:
		        System.Net.IPAddress broadcast = System.Net.IPAddress.Broadcast
		        return broadcast
		    endif
            
		    return networkInterface
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()

		    INSN_184582476:
		    throw new System.NullReferenceException()

		    INSN_18458247B:
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor("Lengths of IP address and subnet mask do not match.") //(String message)
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1845824DC:
		    throw new System.NullReferenceException()

		    INSN_1845824E2:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Void Sleep(System.Int32 milliseconds)

		System.Threading.Thread.Sleep(milliseconds) //(Int32 millisecondsTimeout)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Net.IPAddress CreateAddressFromBytes(System.Byte[] bytes)
		System.Net.IPAddress iPAddress = new System.Net.IPAddress()

		iPAddress..ctor(bytes) //(Byte[] address)
		return iPAddress



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Byte[] ComputeSHAHash(System.Byte[] bytes, System.Int32 offset, System.Int32 count)
		System.Security.Cryptography.SHA256 s_sha = Lidgren.Network.NetUtility.s_sha
		count = offset

		System.Byte[] byteArray = s_sha.ComputeHash(bytes, count, count) //(Byte[] buffer, Int32 offset, Int32 count)
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUtility
	static System.Void .cctor()

		[instruction error - managed method being called is null]
		Lidgren.Network.NetUtility.IsMono = "Mono.Runtime"
		ulong local2 = 0

		[instruction error - managed method being called is null]
		Lidgren.Network.NetUtility.s_timeInitialized = "Mono.Runtime"
		ulong local4 = 0

		System.Security.Cryptography.SHA256 sHA256 = System.Security.Cryptography.SHA256.Create()
		 += 32
		Lidgren.Network.NetUtility.IsMono = sHA256


