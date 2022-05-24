Type: NetRandomSeed


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandomSeed
	static System.UInt32 GetUInt32()
		ulong local0 = 0

		System.UInt64 uInt64 = Lidgren.Network.NetRandomSeed.GetUInt64()
		return uInt64



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandomSeed
	static System.UInt64 GetUInt64()
		ulong local0 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.Byte[] byteArray = .ToByteArray()
		System.Int32 length = byteArray.Length
		System.Byte local7 = byteArray[0]
		System.Byte local8 = byteArray[0]
		System.Byte local9 = byteArray[0]
		System.Byte local10 = byteArray[0]
		System.Byte local11 = byteArray[0]
		System.Byte local12 = byteArray[0]
		System.Byte local13 = byteArray[0]
		System.Byte local14 = byteArray[0]
		  = .

		System.UInt64 platformSeed = Lidgren.Network.NetUtility.GetPlatformSeed()
		local13 = local12
		local13 = local11
		local10 = local9
		local10 = local8
		local10 = local7
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandomSeed
	static System.Void .cctor()
		return


