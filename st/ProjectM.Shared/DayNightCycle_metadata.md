Type: ProjectM.DayNightCycle:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: Time
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ServerTime
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DayNightCycleStartTime
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DayDurationInSeconds
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Cloudiness
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CastlePvPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: PlayerPvPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: MorningMoodTransitionDurationBeforeSunrise
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MorningMoodTransitionDurationAfterSunrise
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: EveningMoodTransitionDurationBeforeSunset
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EveningMoodTransitionDurationAfterSunset
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MorningShadowTransitionDurationBeforeSunrise
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MorningShadowTransitionDurationAfterSunrise
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: EveningShadowTransitionDurationBeforeSunset
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EveningShadowTransitionDurationAfterSunset
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: DurationBeforeSunDamageAfterSunrise
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DayTimeStartInSeconds
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: DayTimeDurationInSeconds
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: NightTimeDurationInSeconds
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: BloodMoonFrequency_Min
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BloodMoonFrequency_Max
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: BloodMoonBuffBonus
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: NextBloodMoonDay
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: DayTimeSpan
		Type: ProjectM.DayTimeSpan
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <TimeSpanTicksSinceStart>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: AmbientBiome
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: GameDateTimeNow
		Type: ProjectM.GameDateTime
		Offset in Defining Type: 0x74
		Has Default: False

	Method: get_TimeSinceMidnight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF960
		Ram Offset 0x1813d0560
		Virtual Method Slot: 65535

	Method: get_TimeSinceDayStart:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF930
		Ram Offset 0x1813d0530
		Virtual Method Slot: 65535

	Method: get_MorningMoodTransitionStart:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF8A0
		Ram Offset 0x1813d04a0
		Virtual Method Slot: 65535

	Method: get_MorningMoodTransitionEnd:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF890
		Ram Offset 0x1813d0490
		Virtual Method Slot: 65535

	Method: get_MorningMoodTransitionDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FABAC0
		Ram Offset 0x180fac6c0
		Virtual Method Slot: 65535

	Method: get_MorningShadowTransitionStart:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF8D0
		Ram Offset 0x1813d04d0
		Virtual Method Slot: 65535

	Method: get_MorningShadowTransitionEnd:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF8C0
		Ram Offset 0x1813d04c0
		Virtual Method Slot: 65535

	Method: get_MorningShadowTransitionDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF8B0
		Ram Offset 0x1813d04b0
		Virtual Method Slot: 65535

	Method: get_EveningMoodTransitionStart:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF850
		Ram Offset 0x1813d0450
		Virtual Method Slot: 65535

	Method: get_EveningMoodTransitionEnd:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF840
		Ram Offset 0x1813d0440
		Virtual Method Slot: 65535

	Method: get_EveningMoodTransitionDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF830
		Ram Offset 0x1813d0430
		Virtual Method Slot: 65535

	Method: get_EveningShadowTransitionStart:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF880
		Ram Offset 0x1813d0480
		Virtual Method Slot: 65535

	Method: get_EveningShadowTransitionEnd:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF870
		Ram Offset 0x1813d0470
		Virtual Method Slot: 65535

	Method: get_EveningShadowTransitionDuration:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CF860
		Ram Offset 0x1813d0460
		Virtual Method Slot: 65535

	Method: get_TimeOfDay:
		Accessibility: Public
		Return Type: ProjectM.TimeOfDay
		File Offset 0x013CF8E0
		Ram Offset 0x1813d04e0
		Virtual Method Slot: 65535

	Method: CalculateNextBloodMoonDay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013CF630
		Ram Offset 0x1813d0230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
	Method: IsBloodMoonDay:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013CF710
		Ram Offset 0x1813d0310
		Virtual Method Slot: 65535

	Method: get_TimeSpanTicksSinceStart:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DD190
		Ram Offset 0x1811ddd90
		Virtual Method Slot: 65535

	Method: set_TimeSpanTicksSinceStart:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013CF980
		Ram Offset 0x1813d0580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 