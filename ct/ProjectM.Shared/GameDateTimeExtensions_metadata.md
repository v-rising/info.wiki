Type: ProjectM.GameDateTimeExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: ToTimeString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x029DFAB0
		Ram Offset 0x1829e0cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dateTime
			Type: ProjectM.GameDateTime
			Default Value: 
	Method: IsInTimeSpan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029DF980
		Ram Offset 0x1829e0b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dateTime
			Type: ProjectM.GameDateTime
			Default Value: 
		Parameter 1:
			Name: timeSpan
			Type: ProjectM.DayTimeSpan
			Default Value: 
	Method: TimeValueCheck:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x029DFA90
		Ram Offset 0x1829e0c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: end
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: currentVal
			Type: System.Int32
			Default Value: 