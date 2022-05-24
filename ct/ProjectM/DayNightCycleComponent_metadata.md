Type: ProjectM.DayNightCycleComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.DayNightCycleComponent/DataClient

	Field: DuskSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DawnSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DayDurationInSeconds
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: GameStartHour
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: GameStartMinute
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MorningMoodTransitionDurationBeforeSunrise
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: MorningMoodTransitionDurationAfterSunrise
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EveningMoodTransitionDurationBeforeSunset
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: EveningMoodTransitionDurationAfterSunset
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MorningShadowTransitionDurationBeforeSunrise
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: MorningShadowTransitionDurationAfterSunrise
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: EveningShadowTransitionDurationBeforeSunset
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: EveningShadowTransitionDurationAfterSunset
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DurationBeforeSunDamageAfterSunrise
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: AmbientEvent
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x58
		Has Default: False

	Field: AmbientBiome
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Cloudiness
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: DayTimeSpan
		Type: ProjectM.DayTimeSpanSettings
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE52A0
		Ram Offset 0x182ae64a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE56B0
		Ram Offset 0x182ae68b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE5710
		Ram Offset 0x182ae6910
		Virtual Method Slot: 65535
