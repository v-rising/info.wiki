Type: SteamNetConnectionID


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
	System.Boolean System.IEquatable<Stunlock.Network.Steam.Wrapper.SteamNetConnectionID>.Equals(Stunlock.Network.Steam.Wrapper.SteamNetConnectionID other)
		System.Boolean local2 = constant1 == other
		return local2



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
	System.Boolean Equals(System.Object obj)
		System.Boolean local2 = constant4 == "{il2cpp field on {'constant9' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}"
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
	System.String ToString()

		System.String string = this.ToString()

		System.String string2 = System.String.Concat("{ConnectionID: ", string, "}") //(String str0, String str1, String str2)
		return string2



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
	static Stunlock.Network.Steam.Wrapper.SteamNetConnectionID op_Implicit(Steamworks.HSteamNetConnection other)
		System.UInt32 local1 = other.m_HSteamNetConnection
		return local1


