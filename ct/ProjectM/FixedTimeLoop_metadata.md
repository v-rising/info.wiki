Type: ProjectM.FixedTimeLoop:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: accumulatedTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: maxTimeSteps
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: fixedTimeStep
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: timeSteps
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02261490
		Ram Offset 0x182262690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeStep
			Type: System.Single
			Default Value: 0.016666668
	Method: BeginUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02261400
		Ram Offset 0x182262600
		Virtual Method Slot: 65535

	Method: ShouldUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02261440
		Ram Offset 0x182262640
		Virtual Method Slot: 65535
