Type: Steamworks.CSteamID:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<Steamworks.CSteamID>
		System.IComparable`1<Steamworks.CSteamID>

	Static Field: Nil
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_SteamID
		Type: System.UInt64
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: OutofDateGS
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: LanModeGS
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: NotInitYetGS
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: NonSteamGS
		Type: Steamworks.CSteamID
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F09FA0
		Ram Offset 0x184f0b1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unAccountID
			Type: Steamworks.AccountID_t
			Default Value: 
		Parameter 1:
			Name: unAccountInstance
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: eUniverse
			Type: Steamworks.EUniverse
			Default Value: 
		Parameter 3:
			Name: eAccountType
			Type: Steamworks.EAccountType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ulSteamID
			Type: System.UInt64
			Default Value: 
	Method: InstancedSet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F09FA0
		Ram Offset 0x184f0b1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unAccountID
			Type: Steamworks.AccountID_t
			Default Value: 
		Parameter 1:
			Name: unInstance
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: eUniverse
			Type: Steamworks.EUniverse
			Default Value: 
		Parameter 3:
			Name: eAccountType
			Type: Steamworks.EAccountType
			Default Value: 
	Method: SetAccountID:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F09FD0
		Ram Offset 0x184f0b1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.AccountID_t
			Default Value: 
	Method: SetAccountInstance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F09FF0
		Ram Offset 0x184f0b1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.UInt32
			Default Value: 
	Method: SetEAccountType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0A010
		Ram Offset 0x184f0b210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.EAccountType
			Default Value: 
	Method: SetEUniverse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0A030
		Ram Offset 0x184f0b230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.EUniverse
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F0A050
		Ram Offset 0x184f0b250
		Virtual Method Slot: 3

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F09EE0
		Ram Offset 0x184f0b0e0
		Virtual Method Slot: 0

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F09F90
		Ram Offset 0x184f0b190
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CA6E90
		Ram Offset 0x180ca8090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: y
			Type: Steamworks.CSteamID
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F0A100
		Ram Offset 0x184f0b300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: y
			Type: Steamworks.CSteamID
			Default Value: 
	Method: op_Explicit:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: op_Explicit:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: that
			Type: Steamworks.CSteamID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EE4BF0
		Ram Offset 0x180ee5df0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Steamworks.CSteamID
			Default Value: 
	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F09ED0
		Ram Offset 0x184f0b0d0
		Virtual Method Slot: 5

		Parameter 0:
			Name: other
			Type: Steamworks.CSteamID
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0A060
		Ram Offset 0x184f0b260
		Virtual Method Slot: 65535
