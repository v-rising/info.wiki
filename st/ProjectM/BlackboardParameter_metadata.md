Type: ProjectM.Sequencer.BlackboardParameter:
	Base Class: 
		System.Object

	Interfaces:

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Type
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Category
		Type: ProjectM.Sequencer.BlackboardParameterCategory
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DefaultValue
		Type: Stunlock.Sequencer.SocketDefaultValue
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Edit
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B3460
		Ram Offset 0x1847b4060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: edit
			Type: System.Boolean
			Default Value: False
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B3610
		Ram Offset 0x1847b4210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: category
			Type: ProjectM.Sequencer.BlackboardParameterCategory
			Default Value: 
		Parameter 3:
			Name: edit
			Type: System.Boolean
			Default Value: False
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B3530
		Ram Offset 0x1847b4130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 2:
			Name: category
			Type: ProjectM.Sequencer.BlackboardParameterCategory
			Default Value: 
		Parameter 3:
			Name: defaultValue
			Type: Stunlock.Sequencer.SocketDefaultValue
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B36F0
		Ram Offset 0x1847b42f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parameter
			Type: ProjectM.Sequencer.BlackboardParameter
			Default Value: 