Type: VivoxUnity.TTSMessage:
	Base Class: 
		System.Object

	Interfaces:

	Field: _state
		Type: VivoxUnity.TTSMessageState
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _numConsumers
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: _duration
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _key
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PropertyChanged
		Type: System.ComponentModel.PropertyChangedEventHandler
		Offset in Defining Type: 0x28
		Has Default: False

	Method: set_State:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x019728C0
		Ram Offset 0x1819734c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: VivoxUnity.TTSMessageState
			Default Value: 
	Method: set_NumConsumers:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01972870
		Ram Offset 0x181973470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_Duration:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01972820
		Ram Offset 0x181973420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Double
			Default Value: 
	Method: get_Key:
		Accessibility: Assembly
		Return Type: System.UInt32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: OnPropertyChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01972790
		Ram Offset 0x181973390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: propertyName
			Type: System.String
			Default Value: 