Type: ScheduleUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ScheduleUtility
	static System.Void CalculateStartIndexAndCount(System.Int32 jobIndex, System.Int32 jobCount, System.Int32 workCount, System.Int32& start, System.Int32& count)
		System.Int32 local5 = workCount * jobIndex
		start.m_value = local5

		if (jobCount > 0)
		     += jobCount
		    start.m_value = constant3
		    return
		     += jobIndex
		    start.m_value = constant3
		endif
        
		return


