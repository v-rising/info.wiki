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
		File Offset 0x013CECB0
		Ram Offset 0x1813cf8b0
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
		File Offset 0x013CF430
		Ram Offset 0x1813d0030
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
		File Offset 0x013CF570
		Ram Offset 0x1813d0170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: GetGameDateTimeNow:
		Accessibility: Public
		Return Type: ProjectM.GameDateTime
		File Offset 0x013CEFA0
		Ram Offset 0x1813cfba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: TotalDays:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x013CF500
		Ram Offset 0x1813d0100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: ProjectM.DayNightCycleExtensions/TimeScale
		File Offset 0x013CF220
		Ram Offset 0x1813cfe20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: ProjectM.DayNightCycleExtensions/TimeScale
		File Offset 0x013CF360
		Ram Offset 0x1813cff60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: totalDayDuration
			Type: System.Single
			Default Value: 
	Method: GetDateInTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CEE90
		Ram Offset 0x1813cfa90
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
		File Offset 0x013CED70
		Ram Offset 0x1813cf970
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
		File Offset 0x013CF5E0
		Ram Offset 0x1813d01e0
		Virtual Method Slot: 65535
