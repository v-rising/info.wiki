Type: ProjectM.UnitUptimeSetting:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ActiveTimeSpace
		Type: ProjectM.TimeSpace
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ActiveHoursDuration
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ActivePercentage
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RespawnVariancePercentage
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: AllowedSpawnTimes
		Type: ProjectM.DayTimeSpan
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SpawnTimeBlob
		Type: ProjectM.DayTimeSpanBlob
		Offset in Defining Type: 0x20
		Has Default: False

	Method: TryGetNextValidTime:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE3B00
		Ram Offset 0x180fe4700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
		Parameter 1:
			Name: s
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: findNextValidTime
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: time
			Type: System.Double
			Default Value: 
	Method: StepForwardOneTimeSpan:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00FE3A90
		Ram Offset 0x180fe4690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: timeSpans
			Type: Unity.Entities.BlobArray`1<ProjectM.DayTimeSpan/MinMaxValue>
			Default Value: 
		Parameter 2:
			Name: yearChanged
			Type: System.Boolean
			Default Value: 
	Method: StepBackOneTimeSpan:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00FE3A20
		Ram Offset 0x180fe4620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: timeSpans
			Type: Unity.Entities.BlobArray`1<ProjectM.DayTimeSpan/MinMaxValue>
			Default Value: 
		Parameter 2:
			Name: yearChanged
			Type: System.Boolean
			Default Value: 