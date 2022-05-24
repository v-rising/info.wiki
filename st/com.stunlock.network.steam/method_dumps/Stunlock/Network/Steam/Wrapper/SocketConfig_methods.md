Type: SocketConfig


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SocketConfig
	static Stunlock.Network.Steam.Wrapper.SocketConfig CreateIPv4(System.String ip, System.UInt16 port)

		[instruction error - managed method being called is null]

		if ("Could not parse IP " == 0)

		    System.Boolean boolean = Stunlock.Network.IPUtility.TryParseStringToIp()

		    if (boolean == False)

		        System.String string = System.String.Concat()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    ip.m_stringLength = 0
		    port.m_value = port
		    ip.m_stringLength = local3
		    ip.m_firstChar = il2cppMethodInfo
		    ip. = 4294967295
		    return ip



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SocketConfig
	static Stunlock.Network.Steam.Wrapper.SocketConfig CreateSDRP2P(System.Int32 steamVirtualPort)
		ulong local1 = 0
		steamVirtualPort.m_value = local1
		steamVirtualPort. = local1
		steamVirtualPort. = local1
		ulong local2 = 0
		steamVirtualPort. = il2cppMethodInfo
		steamVirtualPort. = local2
		steamVirtualPort. = local2
		return steamVirtualPort



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SocketConfig
	static Stunlock.Network.Steam.Wrapper.SocketConfig CreateSDRFakeIp(System.UInt16 fakeIpPort)
		ulong local1 = 0
		fakeIpPort.m_value = local1
		fakeIpPort. = local1
		fakeIpPort. = local1
		ulong local2 = 0
		fakeIpPort. = il2cppMethodInfo
		fakeIpPort. = local2
		fakeIpPort. = local2
		return fakeIpPort



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SocketConfig
	System.Void .ctor(Stunlock.Network.Steam.Wrapper.SocketConfig/Type socketType, System.String readableIP, System.UInt32 ip, System.UInt16 port, System.Int32 steamVirtualPort)
		this.SocketType = socketType
		this.ReadableIP = readableIP
		this.Port = 0
		this.IP = ip
		this.SteamVirtualPort = 0
		return


