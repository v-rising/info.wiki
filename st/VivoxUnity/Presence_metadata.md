Type: VivoxUnity.Presence:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Status
		Type: VivoxUnity.PresenceStatus
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Message
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A93A0
		Ram Offset 0x1818a9fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: status
			Type: VivoxUnity.PresenceStatus
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01971D60
		Ram Offset 0x181972960
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01971D30
		Ram Offset 0x181972930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: VivoxUnity.Presence
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01971E80
		Ram Offset 0x181972a80
		Virtual Method Slot: 2
