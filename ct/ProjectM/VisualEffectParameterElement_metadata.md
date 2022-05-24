Type: ProjectM.Sequencer.VisualEffectParameterElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: ParameterName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BlackboardValueType
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Value
		Type: Stunlock.Sequencer.SocketDefaultValue
		Offset in Defining Type: 0x44
		Has Default: False

	Field: VisualEffectIndex
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False
