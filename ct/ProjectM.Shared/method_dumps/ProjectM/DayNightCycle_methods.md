Type: DayNightCycle


	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_TimeSinceMidnight()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_TimeSinceDayStart()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_MorningMoodTransitionStart()
		System.Single dayTimeStartInSeconds = this.DayTimeStartInSeconds
		return dayTimeStartInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_MorningMoodTransitionEnd()
		System.Single dayTimeStartInSeconds = this.DayTimeStartInSeconds
		return dayTimeStartInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_MorningMoodTransitionDuration()
		System.Single morningMoodTransitionDurationAfterSunrise = this.MorningMoodTransitionDurationAfterSunrise
		return morningMoodTransitionDurationAfterSunrise



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_MorningShadowTransitionStart()
		System.Single dayTimeStartInSeconds = this.DayTimeStartInSeconds
		return dayTimeStartInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_MorningShadowTransitionEnd()
		System.Single dayTimeStartInSeconds = this.DayTimeStartInSeconds
		return dayTimeStartInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_MorningShadowTransitionDuration()
		System.Single morningShadowTransitionDurationAfterSunrise = this.MorningShadowTransitionDurationAfterSunrise
		return morningShadowTransitionDurationAfterSunrise



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_EveningMoodTransitionStart()
		System.Single dayTimeDurationInSeconds = this.DayTimeDurationInSeconds
		return dayTimeDurationInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_EveningMoodTransitionEnd()
		System.Single dayTimeDurationInSeconds = this.DayTimeDurationInSeconds
		return dayTimeDurationInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_EveningMoodTransitionDuration()
		System.Single eveningMoodTransitionDurationAfterSunset = this.EveningMoodTransitionDurationAfterSunset
		return eveningMoodTransitionDurationAfterSunset



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_EveningShadowTransitionStart()
		System.Single dayTimeDurationInSeconds = this.DayTimeDurationInSeconds
		return dayTimeDurationInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_EveningShadowTransitionEnd()
		System.Single dayTimeDurationInSeconds = this.DayTimeDurationInSeconds
		return dayTimeDurationInSeconds



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_EveningShadowTransitionDuration()
		System.Single eveningShadowTransitionDurationAfterSunset = this.EveningShadowTransitionDurationAfterSunset
		return eveningShadowTransitionDurationAfterSunset



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	ProjectM.TimeOfDay get_TimeOfDay()
		System.Single dayTimeStartInSeconds = this.DayTimeStartInSeconds
		ulong local3 = 0

		if (dayTimeStartInSeconds <= local3)
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Void CalculateNextBloodMoonDay(Unity.Mathematics.Random random)
		System.UInt32 local2 = random.state
		System.Int32 nextBloodMoonDay = this.NextBloodMoonDay
		System.Int32 local5 = nextBloodMoonDay + 1

		if (nextBloodMoonDay == 0)
		    System.Int32 bloodMoonFrequency_Max = this.BloodMoonFrequency_Max
		    System.Int32 local7 = bloodMoonFrequency_Max * local2
		    local7 += il2cppMethodInfo
		    this.NextBloodMoonDay = local7
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Boolean IsBloodMoonDay()

		if ( == this.NextBloodMoonDay)
		    ulong local3 = 0
		    System.Int64 local4 = 1
		    return local4
		endif
        

		if ( != 1)
            goto INSN_182D31696
        endif
		System.Single dayTimeStartInSeconds = this.DayTimeStartInSeconds
		ulong local7 = 0

		if (dayTimeStartInSeconds < local7)

		    INSN_182D31696:
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Single get_TimeSpanTicksSinceStart()
		System.Single TimeSpanTicksSinceStart = this.<TimeSpanTicksSinceStart>k__BackingField
		return TimeSpanTicksSinceStart



	Generated Pseudocode:

	Declaring Type: ProjectM.DayNightCycle
	System.Void set_TimeSpanTicksSinceStart(System.Single value)
		this.<TimeSpanTicksSinceStart>k__BackingField = value
		return


