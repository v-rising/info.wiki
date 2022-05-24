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
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 65535

	Method: CreateNew:
		Accessibility: Public
		Return Type: ProjectM.Sequencer.BlackboardParameterMapper
		File Offset 0x047B31C0
		Ram Offset 0x1847b3dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.String
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x008BE4E0
		Ram Offset 0x1808bf0e0
		Virtual Method Slot: 2

	Method: GetDeterministicHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x047B3220
		Ram Offset 0x1847b3e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceAsset
			Type: UnityEngine.Object
			Default Value: 