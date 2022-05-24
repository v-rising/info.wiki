Type: SteamNetworkingIPAddr


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingIPAddr
	System.Void SetIPv4(System.UInt32 nIP, System.UInt16 nPort)
		. = 11
		. = 38
		ulong local7 = 0
		ulong local8 = 0
		this.m_ipv6 = local8
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingIPAddr
	System.UInt32 GetIPv4()
		ulong local9 = 0
		ulong local10 = 0
		this.m_ipv6 = local10
		return local9



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamNetworkingIPAddr
	System.Boolean Equals(Steamworks.SteamNetworkingIPAddr x)
		ulong local3 = 0
		this.m_ipv6 = 
		x.m_ipv6 = 
		System.Boolean local8 = local3 != 0
		return local8


