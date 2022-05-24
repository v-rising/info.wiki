Type: DayNightCycleExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Void AddTime(ProjectM.DayNightCycle& cycle, System.Double time)

		ProjectM.GameDateTime gameDateTimeNow = ProjectM.DayNightCycleExtensions.GetGameDateTimeNow()
		cycle.GameDateTimeNow = constant20
		System.Byte hour = gameDateTimeNow.Hour
		cycle.GameDateTimeNow.Hour = hour
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Void SetTime(ProjectM.DayNightCycle& cycle, System.Double time)

		ProjectM.GameDateTime gameDateTimeNow = ProjectM.DayNightCycleExtensions.GetGameDateTimeNow()
		cycle.GameDateTimeNow = constant20
		System.Byte hour = gameDateTimeNow.Hour
		cycle.GameDateTimeNow.Hour = hour
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Void UpdateTime(ProjectM.DayNightCycle& cycle)

		ProjectM.GameDateTime gameDateTimeNow = ProjectM.DayNightCycleExtensions.GetGameDateTimeNow()
		cycle.GameDateTimeNow = constant10
		System.Byte hour = gameDateTimeNow.Hour
		cycle.GameDateTimeNow.Hour = hour
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static ProjectM.GameDateTime GetGameDateTimeNow(ProjectM.DayNightCycle& dayNightCycle)
		ulong local1 = 0

		ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		System.Int32 monthsPerYear = ProjectM.DayNightCycleExtensions.MonthsPerYear
		System.Int32 daysPerMonth = ProjectM.DayNightCycleExtensions.DaysPerMonth
		System.UInt64 local16 = local14 * 
		 += 
		 += constant11
		System.Int64 local17 = constant11 * 7
		 -= local17
		dayNightCycle.Time = local11
		dayNightCycle.DayNightCycleStartTime = local8
		return dayNightCycle



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Int32 TotalDays(ProjectM.DayNightCycle& dayNightCycle)
		return Math



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static ProjectM.DayNightCycleExtensions/TimeScale GetTimeScale(ProjectM.DayNightCycle& dayNightCycle)
		ulong local1 = 0
		System.Single local2 =  / 1440
		System.Single local3 = local2 * 60
		System.Single local4 = local3 * 7
		dayNightCycle.Time = local2
		return dayNightCycle



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static ProjectM.DayNightCycleExtensions/TimeScale GetTimeScale(System.Single totalDayDuration)
		System.Single local1 = totalDayDuration / 1440
		System.Single local2 = local1 * 60
		System.Single local3 = local2 * 7
		return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Single GetDateInTime(ProjectM.DayNightCycle& dayNightCycle, ProjectM.DateDuration& duration)

		ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Single GetDateInTime(ProjectM.DayNightCycle& dayNightCycle, System.Int32 years, System.Int32 months, System.Int32 weeks, System.Int32 days, System.Int32 hours, System.Int32 minutes)

		ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycleExtensions
	static System.Void .cctor()
		. = 12
		return


