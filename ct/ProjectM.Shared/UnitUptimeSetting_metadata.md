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
		File Offset 0x027E0260
		Ram Offset 0x1827e1460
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
		File Offset 0x027E01F0
		Ram Offset 0x1827e13f0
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
		File Offset 0x027E0180
		Ram Offset 0x1827e1380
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