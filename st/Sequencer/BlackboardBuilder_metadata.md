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
		File Offset 0x0455D760
		Ram Offset 0x18455e360
		Virtual Method Slot: 65535

	Method: get_BlackboardRegisters:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegister[]
		File Offset 0x0455D7B0
		Ram Offset 0x18455e3b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455D570
		Ram Offset 0x18455e170
		Virtual Method Slot: 65535

	Method: AddMapping:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455C3E0
		Ram Offset 0x18455cfe0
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
		File Offset 0x0455C870
		Ram Offset 0x18455d470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetParameterGuid:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0117E2A0
		Ram Offset 0x18117eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetParameterGuidForParent:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0117E2A0
		Ram Offset 0x18117eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: AddConstant:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0455BD20
		Ram Offset 0x18455c920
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
		File Offset 0x0455C450
		Ram Offset 0x18455d050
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
		File Offset 0x0455C660
		Ram Offset 0x18455d260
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
		File Offset 0x0455C560
		Ram Offset 0x18455d160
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
		File Offset 0x0455C920
		Ram Offset 0x18455d520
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
		File Offset 0x0455C940
		Ram Offset 0x18455d540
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
		File Offset 0x0455CCD0
		Ram Offset 0x18455d8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterType:
		Accessibility: Public
		Return Type: Stunlock.Sequencer.BlackboardRegisterType
		File Offset 0x0455D1B0
		Ram Offset 0x18455ddb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0455CF10
		Ram Offset 0x18455db10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0455D0B0
		Ram Offset 0x18455dcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetRegisterIndexWithName:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0455CD70
		Ram Offset 0x18455d970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: HasRegister:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455D550
		Ram Offset 0x18455e150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: HasRegisterWithName:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0455D480
		Ram Offset 0x18455e080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: FindIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0455C7B0
		Ram Offset 0x18455d3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD09D0
		Ram Offset 0x180bd15d0
		Virtual Method Slot: 65535

	Method: GetSizeOfRegister:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0455D210
		Ram Offset 0x18455de10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 