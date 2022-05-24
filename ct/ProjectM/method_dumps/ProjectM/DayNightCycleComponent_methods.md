Type: DayNightCycleComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		ProjectM.DayTimeSpanSettings dayTimeSpan = this.DayTimeSpan
		ulong local9 = 0
		ulong local10 = 0
		  =  * .
		System.Single local14 =  * timeScale.TimePerHour
		System.Single local15 =  * timeScale.TimePerHour
		System.Single local16 =  * timeScale.TimePerHour
		System.Single local17 =  * timeScale.TimePerHour

		ProjectM.DayTimeSpan dayTimeSpan2 = local9.Convert()
		local13 = local14
		local13 = local11
		local20 = local12

		System.Boolean boolean = local9.AddComponentData<ProjectM.DayNightCycle>(entity, local10) //(Entity entity, T componentData)
		ProjectM.Sequencer.SequenceField duskSequenceField = this.DuskSequenceField

		duskSequenceField.Convert()
		ProjectM.Sequencer.SequenceField dawnSequenceField = this.DawnSequenceField

		dawnSequenceField.Convert(this, conversionSystem, local4) //(Object creator, GameObjectConversionSystem conversionSystem, SequenceGUID& sequenceGUID)

		System.Boolean boolean2 = dawnSequenceField.AddComponentData<ProjectM.DayNightCycleComponent/DataClient>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.DayNightCycle>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleComponent
	System.Void .ctor()
		this.DayDurationInSeconds = 1440
		this.GameStartHour = 10
		this.AmbientBiome = 1

		base..ctor()
		return


