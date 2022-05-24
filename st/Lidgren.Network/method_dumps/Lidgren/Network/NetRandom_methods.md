Type: NetRandom


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Void .ctor()

		base..ctor()
		ulong local2 = 0

		System.UInt64 uInt64 = Lidgren.Network.NetRandomSeed.GetUInt64()

		System.Linq.Enumerable/Iterator`1<TSource> iterator = base.Clone()
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Void Initialize(System.UInt32 seed)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("Implement this in inherited classes") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.UInt32 NextUInt32()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("Implement this in inherited classes") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Int32 Next()

		System.UInt32 uInt32 = this.NextUInt32()

		if (uInt32 == 0x7FFFFFFF)

		    System.UInt32 uInt322 = this.NextUInt32()
		endif
        
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Int32 NextInt32()

		System.UInt32 uInt32 = this.NextUInt32()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Double NextDouble()

		System.UInt32 uInt32 = this.NextUInt32()
		return 



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Double Sample()

		System.UInt32 uInt32 = this.NextUInt32()
		return 



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Int32 Next(System.Int32 maxValue)

		System.Double double = this.NextDouble()
		return constant1



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	System.Int32 Next(System.Int32 minValue, System.Int32 maxValue)

		System.Double double = this.NextDouble()
		maxValue -= minValue
		 += minValue
		return constant1



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetRandom
	static System.Void .cctor()
		Lidgren.Network.MWCRandom mWCRandom = new Lidgren.Network.MWCRandom()

		mWCRandom..ctor()
		. = mWCRandom


