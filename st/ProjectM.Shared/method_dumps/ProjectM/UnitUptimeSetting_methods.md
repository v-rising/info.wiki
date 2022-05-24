Type: UnitUptimeSetting


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSetting
	System.Boolean TryGetNextValidTime(ProjectM.DayNightCycle dayNightCycle, System.Single s, System.Boolean findNextValidTime, System.Double& time)

		[instruction error - managed method being called is null]

		if (DayNightCycleExtensions == 0)

		    if (s > 1)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local7 = 0

		if (DayNightCycleExtensions != 0)
            goto INSN_180FE47B0
        endif

		if (local7 <= s)
            goto INSN_180FE47B3
        endif

		INSN_180FE47B0:

		INSN_180FE47B3:

		if (constant10 == 1)
            goto INSN_180FE47D5
        endif

		if (constant10 != 0)
            goto INSN_180FE480F
        endif
		System.Single activeHoursDuration = this.ActiveHoursDuration
		System.Single local10 = activeHoursDuration * 60
		System.Single local11 = local10 * 60

		INSN_180FE47D5:

		ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		System.Single local14 =  * this.ActiveHoursDuration

		INSN_180FE480F:
		System.Single local15 =  * this.RespawnVariancePercentage

		ProjectM.DayNightCycleExtensions/TimeScale timeScale2 = ProjectM.DayNightCycleExtensions.GetTimeScale()

		ProjectM.DayTimeSpanData value = .Value
		ulong local20 = 0

		if ( <= local20)
            goto INSN_180FE4903
        endif

		ProjectM.DayTimeSpan/MinMaxValue item = value.Item

		if ( >= local20)
            goto INSN_180FE4900
        endif
		local20 += 1

		INSN_180FE4900:

		INSN_180FE4903:

		if (local20 == -1)
            goto INSN_180FE4A57
        endif

		if ( == local20)
            goto INSN_180FE4A57
        endif

		ProjectM.DayTimeSpan/MinMaxValue item2 = value.Item
		ulong local23 = 0
		ulong local24 = 0

		System.Single dateInTime = ProjectM.DayNightCycleExtensions.GetDateInTime(dayNightCycle, local20, local24, local23, local20, local20, local20) //(DayNightCycle& dayNightCycle, Int32 years, Int32 months, Int32 weeks, Int32 days, Int32 hours, Int32 minutes)

		if (findNextValidTime == False)
            goto INSN_180FE4A57
        endif

		if (findNextValidTime > False)
            goto INSN_180FE4A3C
        endif
		System.Int32 1 = 1

		ProjectM.DayTimeSpan/MinMaxValue item3 = value.Item

		INSN_180FE4A3C:

		INSN_180FE4A57:
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSetting
	System.Int32 StepForwardOneTimeSpan(System.Int32 currentIndex, Unity.Entities.BlobArray`1<ProjectM.DayTimeSpan/MinMaxValue>& timeSpans, System.Boolean& yearChanged)
		currentIndex += 1
		ulong local4 = 0
		return local4
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitUptimeSetting
	System.Int32 StepBackOneTimeSpan(System.Int32 currentIndex, Unity.Entities.BlobArray`1<ProjectM.DayTimeSpan/MinMaxValue>& timeSpans, System.Boolean& yearChanged)
		  = timeSpans.
		return 
		return constant4


