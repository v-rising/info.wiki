Type: ProjectM.DayNightCycleExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.DayNightCycleExtensions/TimeScale

	Static Field: DaysPerMonth
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MonthsPerYear
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: AddTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D2F930
		Ram Offset 0x182d30b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cycle
			Type: ProjectM.DayNightCycle
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Double
			Default Value: 
	Method: SetTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D300B0
		Ram Offset 0x182d312b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cycle
			Type: ProjectM.DayNightCycle
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Double
			Default Value: 
	Method: UpdateTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D301F0
		Ram Offset 0x182d313f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: GetGameDateTimeNow:
		Accessibility: Public
		Return Type: ProjectM.GameDateTime
		File Offset 0x02D2FC20
		Ram Offset 0x182d30e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: TotalDays:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02D30180
		Ram Offset 0x182d31380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: ProjectM.DayNightCycleExtensions/TimeScale
		File Offset 0x02D2FEA0
		Ram Offset 0x182d310a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: ProjectM.DayNightCycleExtensions/TimeScale
		File Offset 0x02D2FFE0
		Ram Offset 0x182d311e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: totalDayDuration
			Type: System.Single
			Default Value: 
	Method: GetDateInTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02D2FB10
		Ram Offset 0x182d30d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
		Parameter 1:
			Name: duration
			Type: ProjectM.DateDuration
			Default Value: 
	Method: GetDateInTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02D2F9F0
		Ram Offset 0x182d30bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
		Parameter 1:
			Name: years
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: months
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: weeks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: days
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: hours
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: minutes
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D30260
		Ram Offset 0x182d31460
		Virtual Method Slot: 65535
