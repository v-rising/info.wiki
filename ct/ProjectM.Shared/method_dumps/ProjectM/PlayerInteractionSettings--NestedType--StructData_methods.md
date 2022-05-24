Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings/StructData
	static System.Void Serialize(ProjectM.PlayerInteractionSettings/StructData settings, Stunlock.Network.NetBufferOut& netBuffer)

		ProjectM.StartEndTimeData/StructData.Serialize()

		ProjectM.StartEndTimeData/StructData.Serialize()

		ProjectM.StartEndTimeData/StructData.Serialize()
		ProjectM.StartEndTimeData/StructData vSCastleWeekendTime = settings.VSCastleWeekendTime

		ProjectM.StartEndTimeData/StructData.Serialize(vSCastleWeekendTime, netBuffer) //(StructData settings, NetBufferOut& netBuffer)

		netBuffer.Write()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings/StructData
	static ProjectM.PlayerInteractionSettings/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Byte byte = il2cppMethodInfo.ReadByte()
		netBuffer.m_data = byte
		netBuffer.m_bitLength = 
		return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings/StructData
	System.DateTime GetDateTime()

		if (constant4 <= 5)
		     += 6.3706613826E-314
		    ulong local2 = 0

		    System.DateTime utcNow = System.DateTime.UtcNow
		    return utcNow
		    ulong local4 = 0

		    System.DateTime utcNow2 = System.DateTime.UtcNow

		    System.DateTime dateTime = .AddHours(6.3706613826E-314) //(Double value)
		    return dateTime
		    ulong local8 = 0

		    System.DateTime utcNow3 = System.DateTime.UtcNow

		    System.DateTime dateTime2 = .AddHours(6.3706613826E-314) //(Double value)
		    return dateTime2
		    ulong local12 = 0

		    System.DateTime utcNow4 = System.DateTime.UtcNow

		    System.DateTime dateTime3 = .AddHours(6.3706613826E-314) //(Double value)
		    return dateTime3
		    ulong local16 = 0

		    System.DateTime utcNow5 = System.DateTime.UtcNow

		    System.DateTime dateTime4 = .AddHours(6.3706613826E-314) //(Double value)
		    return dateTime4
		endif
        
		ulong local20 = 0

		System.DateTime now = System.DateTime.Now
		return now
		local20 += 



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings/StructData
	System.Boolean IsVSPlayerActive()

		System.DateTime dateTime = this.GetDateTime()

		System.DayOfWeek dayOfWeek = .DayOfWeek

		if (dayOfWeek != 6)

		    System.DayOfWeek dayOfWeek2 = .DayOfWeek

		    if (dayOfWeek2 != 0)

		        System.Int32 hour = .Hour

		        System.Int32 minute = .Minute
		    else

		        System.Int32 hour2 = .Hour

		        System.Int32 minute2 = .Minute
		    endif
            

		    System.Boolean isWithinSpan = .IsWithinSpan(hour2, minute2) //(Int32 hour, Int32 minute)
		    return isWithinSpan



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerInteractionSettings/StructData
	System.Boolean IsVSCastleActive()

		System.DateTime dateTime = this.GetDateTime()

		System.DayOfWeek dayOfWeek = .DayOfWeek

		if (dayOfWeek != 6)

		    System.DayOfWeek dayOfWeek2 = .DayOfWeek

		    if (dayOfWeek2 != 0)

		        System.Int32 hour = .Hour

		        System.Int32 minute = .Minute
		    else

		        System.Int32 hour2 = .Hour

		        System.Int32 minute2 = .Minute
		    endif
            

		    System.Boolean isWithinSpan = .IsWithinSpan(hour2, minute2) //(Int32 hour, Int32 minute)
		    return isWithinSpan


