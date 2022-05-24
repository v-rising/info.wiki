Type: MWCRandom


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.MWCRandom
	System.Void .ctor()

		base..ctor()
		ulong local2 = 0

		System.UInt64 uInt64 = Lidgren.Network.NetRandomSeed.GetUInt64()

		this.Initialize(uInt64) //(UInt32 seed)
		ulong local4 = 0

		System.UInt64 uInt642 = Lidgren.Network.NetRandomSeed.GetUInt64()
		this.m_w = uInt642
		this.m_z = uInt642
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.MWCRandom
	System.Void Initialize(System.UInt32 seed)
		System.Int64 local2 = seed * 0x1000193
		this.m_w = seed
		this.m_z = local2
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.MWCRandom
	System.Void Initialize(System.UInt64 seed)
		this.m_w = seed
		this.m_z = seed
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.MWCRandom
	System.UInt32 NextUInt32()
		System.UInt32 uInt32 = this.m_z
		System.Int64 local2 = uInt32 * 0x9069
		local2 += uInt32
		System.UInt32 uInt322 = this.m_w
		this.m_z = local2
		System.Int64 local4 = uInt322 * 0x4650
		local4 += uInt322
		this.m_w = local4
		local2 += local4
		return local2



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.MWCRandom
	static System.Void .cctor()
		Lidgren.Network.MWCRandom mWCRandom = new Lidgren.Network.MWCRandom()

		mWCRandom..ctor()
		Lidgren.Network.MWCRandom.Instance = mWCRandom


