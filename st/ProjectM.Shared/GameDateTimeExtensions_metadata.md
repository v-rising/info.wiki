Type: ProjectM.GameDateTimeExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: ToTimeString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B22610
		Ram Offset 0x184b23210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dateTime
			Type: ProjectM.GameDateTime
			Default Value: 
	Method: IsInTimeSpan:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B224E0
		Ram Offset 0x184b230e0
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
		File Offset 0x04B225F0
		Ram Offset 0x184b231f0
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