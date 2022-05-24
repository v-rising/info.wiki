Type: SteamIPAddress_t


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamIPAddress_t
	System.Net.IPAddress ToIPAddress()

		if (this.m_eType != 0)
		    System.Byte[] local1 = new System.Byte[16]

		    System.Byte[] bytes = System.BitConverter.GetBytes()
		    ulong local5 = 0

		    bytes.CopyTo(local1, local5) //(Array array, Int32 index)
		    System.Int64 m_ip1 = this.m_ip1

		    System.Byte[] bytes2 = System.BitConverter.GetBytes(m_ip1) //(Int64 value)
		    System.Int32 8 = 8

		    bytes2.CopyTo(local1, 8) //(Array array, Int32 index)
		else

		    System.Byte[] bytes3 = System.BitConverter.GetBytes()
		    System.Byte[] local12 = new System.Byte[4]
		    System.Byte local13 = bytes3[0]
		    local12[0] = local13
		    System.Byte local14 = bytes3[0]
		    local12[0] = local14
		    System.Byte local15 = bytes3[0]
		    local12[0] = local15
		    System.Byte local16 = bytes3[0]
		    local12[0] = local16
		endif
        
		System.Net.IPAddress iPAddress = new System.Net.IPAddress()

		iPAddress..ctor(local12) //(Byte[] address)
		return iPAddress
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamIPAddress_t
	System.String ToString()

		System.Net.IPAddress iPAddress = this.ToIPAddress()

		[instruction error - managed method being called is null]
		return iPAddress
		throw new System.NullReferenceException()


