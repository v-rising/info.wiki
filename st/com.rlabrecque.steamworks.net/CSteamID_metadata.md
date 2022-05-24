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
		File Offset 0x0374F030
		Ram Offset 0x18374fc30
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
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ulSteamID
			Type: System.UInt64
			Default Value: 
	Method: InstancedSet:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0374F030
		Ram Offset 0x18374fc30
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
		File Offset 0x0374F060
		Ram Offset 0x18374fc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.AccountID_t
			Default Value: 
	Method: SetAccountInstance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0374F080
		Ram Offset 0x18374fc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.UInt32
			Default Value: 
	Method: SetEAccountType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0374F0A0
		Ram Offset 0x18374fca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.EAccountType
			Default Value: 
	Method: SetEUniverse:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0374F0C0
		Ram Offset 0x18374fcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.EUniverse
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0374F0E0
		Ram Offset 0x18374fce0
		Virtual Method Slot: 3

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0374EF70
		Ram Offset 0x18374fb70
		Virtual Method Slot: 0

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0374F020
		Ram Offset 0x18374fc20
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018E72F0
		Ram Offset 0x1818e7ef0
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
		File Offset 0x0374F190
		Ram Offset 0x18374fd90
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
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: op_Explicit:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: that
			Type: Steamworks.CSteamID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0111AF40
		Ram Offset 0x18111bb40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Steamworks.CSteamID
			Default Value: 
	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0374EF60
		Ram Offset 0x18374fb60
		Virtual Method Slot: 5

		Parameter 0:
			Name: other
			Type: Steamworks.CSteamID
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0374F0F0
		Ram Offset 0x18374fcf0
		Virtual Method Slot: 65535
