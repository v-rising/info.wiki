Type: Stunlock.Sequencer.BlackboardBuilder:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _ConstantNameCache
		Type: Stunlock.Sequencer.ConstantNameCache
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _BlackboardRegisters
		Type: Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _BlackboardContants
		Type: Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BlackboardParameterMappings
		Type: System.Collections.Generic.Dictionary`2<System.String,System.String>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CreatedConstants
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RegisterSize
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TopLevelScope
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_BlackboardContants:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardConstant[]
		File Offset 0x05E82C20
		Ram Offset 0x185e83e20
		Virtual Method Slot: 65535

	Method: get_BlackboardRegisters:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegister[]
		File Offset 0x05E82C70
		Ram Offset 0x185e83e70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E82A30
		Ram Offset 0x185e83c30
		Virtual Method Slot: 65535

	Method: AddMapping:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E818A0
		Ram Offset 0x185e82aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromGuid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: toGuid
			Type: System.String
			Default Value: 
	Method: GetMappedGuidIfExists:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E81D30
		Ram Offset 0x185e82f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetParameterGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00D26780
		Ram Offset 0x180d27980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetParameterGuidForParent:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00D26780
		Ram Offset 0x180d27980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: AddConstant:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E811E0
		Ram Offset 0x185e823e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
		Parameter 1:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: AddRegisterWithName:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E81910
		Ram Offset 0x185e82b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
	Method: CreateRegister:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E81B20
		Ram Offset 0x185e82d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
	Method: AddRegister:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E81A20
		Ram Offset 0x185e82c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: GetOrAddRegister:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E81DE0
		Ram Offset 0x185e82fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: GetOrAddRegister:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E81E00
		Ram Offset 0x185e83000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: GetRegisterDefaultValue:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.SocketDefaultValue
		File Offset 0x05E82190
		Ram Offset 0x185e83390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x05E82670
		Ram Offset 0x185e83870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E823D0
		Ram Offset 0x185e835d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E82570
		Ram Offset 0x185e83770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterIndexWithName:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E82230
		Ram Offset 0x185e83430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: HasRegister:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E82A10
		Ram Offset 0x185e83c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: HasRegisterWithName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E82940
		Ram Offset 0x185e83b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: FindIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x05E81C70
		Ram Offset 0x185e82e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76B20
		Ram Offset 0x180c77d20
		Virtual Method Slot: 65535

	Method: GetSizeOfRegister:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E826D0
		Ram Offset 0x185e838d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 