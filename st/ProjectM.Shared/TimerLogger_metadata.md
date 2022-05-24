Type: ProjectM.TimerLogger:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: _CreatedAt
		Type: System.DateTime
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TimerName
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Timer:
		Accessibility: Public
		Return Type: ProjectM.TimerLogger
		File Offset 0x00FDB830
		Ram Offset 0x180fdc430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerName
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FDB8B0
		Ram Offset 0x180fdc4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timerName
			Type: System.String
			Default Value: 
	Method: System.IDisposable.Dispose:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FDB700
		Ram Offset 0x180fdc300
		Virtual Method Slot: 4
