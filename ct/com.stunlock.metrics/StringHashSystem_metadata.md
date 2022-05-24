Type: StunShared.StringHashSystem:
	Base Class: 
		System.Object

	Interfaces:

	Field: HashType
		Type: StunShared.HashType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: InitialCapacity
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: _HashToString
		Type: StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StringToHash
		Type: StunCore.Concurrency.ConcurrentDictionary`2<System.String,System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F48910
		Ram Offset 0x183f49b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hashType
			Type: StunShared.HashType
			Default Value: 
		Parameter 1:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03F48400
		Ram Offset 0x183f49600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: TryGet:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F488A0
		Ram Offset 0x183f49aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nameHash
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
	Method: GetOrAddHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03F48810
		Ram Offset 0x183f49a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 