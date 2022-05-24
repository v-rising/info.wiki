Type: CSteamID


	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void .ctor(Steamworks.AccountID_t unAccountID, System.UInt32 unAccountInstance, Steamworks.EUniverse eUniverse, Steamworks.EAccountType eAccountType)
		System.Int32 local5 = eUniverse.value__
		System.UInt32 local6 = unAccountID.m_AccountID
		this.m_SteamID = local5
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void .ctor(System.UInt64 ulSteamID)
		this.m_SteamID = ulSteamID
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void InstancedSet(Steamworks.AccountID_t unAccountID, System.UInt32 unInstance, Steamworks.EUniverse eUniverse, Steamworks.EAccountType eAccountType)
		System.Int32 local5 = eUniverse.value__
		System.UInt32 local6 = unAccountID.m_AccountID
		this.m_SteamID = local5
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void SetAccountID(Steamworks.AccountID_t other)
		System.UInt32 local2 = other.m_AccountID
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void SetAccountInstance(System.UInt32 other)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void SetEAccountType(Steamworks.EAccountType other)
		System.Int32 local2 = other.value__
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Void SetEUniverse(Steamworks.EUniverse other)
		System.Int32 local2 = other.value__
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.String ToString()

		System.String string = this.ToString()
		return string



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Boolean Equals(System.Object other)

		if (other != 0)

		    if (other != 0)
		        System.Boolean local3 = constant10 == "{il2cpp field on {'constant16' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}"
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Int32 GetHashCode()

		System.Int32 hashCode = this.GetHashCode()
		return hashCode



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	static System.Boolean op_Equality(Steamworks.CSteamID x, Steamworks.CSteamID y)
		System.Boolean local2 = x == y
		return local2



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	static System.Boolean op_Inequality(Steamworks.CSteamID x, Steamworks.CSteamID y)
		System.Boolean local2 = x != y
		return local2



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	static Steamworks.CSteamID op_Explicit(System.UInt64 value)
		return value



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	static System.UInt64 op_Explicit(Steamworks.CSteamID that)
		return that



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Boolean Equals(Steamworks.CSteamID other)
		System.Boolean local2 = constant1 == other
		return local2



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	System.Int32 CompareTo(Steamworks.CSteamID other)

		System.Int32 int32 = this.CompareTo()
		return int32



	Generated Pseudocode:

	Declaring Type: Steamworks.CSteamID
	static System.Void .cctor()
		ulong local0 = 0
		Steamworks.CSteamID.Nil = local0
		Steamworks.CSteamID.OutofDateGS = local0
		Steamworks.CSteamID.LanModeGS = 0x100000000000000
		. = 1
		. = 2
		return


