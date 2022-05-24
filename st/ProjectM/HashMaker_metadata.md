Type: ProjectM.Sequencer.HashMaker:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _Current
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Seed
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04874570
		Ram Offset 0x184875170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seed
			Type: System.Int32
			Default Value: 
	Method: Generate:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04874540
		Ram Offset 0x184875140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentHash
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: currentSettingHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: use
			Type: System.Boolean
			Default Value: 