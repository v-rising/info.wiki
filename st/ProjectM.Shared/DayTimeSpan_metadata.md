Type: ProjectM.DayTimeSpan:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.DayTimeSpan/MinMaxValue

	Field: Days
		Type: ProjectM.TimeSpanWeekDayFlag
		Offset in Defining Type: 0x0
		Has Default: False

	Field: StartMonth
		Type: System.Byte
		Offset in Defining Type: 0x4
		Has Default: False

	Field: EndMonth
		Type: System.Byte
		Offset in Defining Type: 0x5
		Has Default: False

	Field: StartHour
		Type: System.Byte
		Offset in Defining Type: 0x6
		Has Default: False

	Field: StartMinute
		Type: System.Byte
		Offset in Defining Type: 0x7
		Has Default: False

	Field: EndHour
		Type: System.Byte
		Offset in Defining Type: 0x8
		Has Default: False

	Field: EndMinute
		Type: System.Byte
		Offset in Defining Type: 0x9
		Has Default: False

	Field: HasValue
		Type: System.Boolean
		Offset in Defining Type: 0xA
		Has Default: False

	Method: Default:
		Accessibility: Public
		Return Type: ProjectM.DayTimeSpan
		File Offset 0x013CFC30
		Ram Offset 0x1813d0830
		Virtual Method Slot: 65535

	Method: GetDayNightSpanBlob:
		Accessibility: Public
		Return Type: ProjectM.DayTimeSpanBlob
		File Offset 0x013CFC70
		Ram Offset 0x1813d0870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dts
			Type: ProjectM.DayTimeSpan
			Default Value: 
	Method: MergeTimes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013D03A0
		Ram Offset 0x1813d0fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mergedTimeSpans
			Type: Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue>
			Default Value: 
	Method: SplitByWeekDays:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue>
		File Offset 0x013D0830
		Ram Offset 0x1813d1430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeSpans
			Type: Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue>
			Default Value: 
		Parameter 1:
			Name: weekDayFlag
			Type: ProjectM.TimeSpanWeekDayFlag
			Default Value: 
		Parameter 2:
			Name: minutesPerDay
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: minutesPerWeek
			Type: System.Int32
			Default Value: 
	Method: SplitByTime:
		Accessibility: Private
		Return Type: Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue>
		File Offset 0x013D04D0
		Ram Offset 0x1813d10d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeSpans
			Type: Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue>
			Default Value: 
		Parameter 1:
			Name: minuteValue
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: start
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: end
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: max
			Type: System.Int32
			Default Value: 