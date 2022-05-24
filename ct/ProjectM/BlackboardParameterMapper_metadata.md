Type: ProjectM.Sequencer.BlackboardParameterMapper:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Guid
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: UseOverride
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _Version
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: DefaultValue
		Type: Stunlock.Sequencer.SocketDefaultValue
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_CurrentVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 65535

	Method: CreateNew:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterMapper
		File Offset 0x01DEF900
		Ram Offset 0x181df0b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01DEFB40
		Ram Offset 0x181df0d40
		Virtual Method Slot: 2

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01DEF960
		Ram Offset 0x181df0b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 