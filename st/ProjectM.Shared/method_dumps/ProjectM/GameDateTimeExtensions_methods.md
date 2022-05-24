Type: GameDateTimeExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDateTimeExtensions
	static System.String ToTimeString(ProjectM.GameDateTime& dateTime)
		System.Object[] local2 = new System.Object[7]
		System.UInt32 year = dateTime.Year

		if (local2 != 0)

		    if (local2 == 0)
                goto INSN_184B234F7
            endif
		endif
        
		local2[0] = local2
		System.Byte month = dateTime.Month

		if (month == constant21)
            goto INSN_184B2331F
        endif

		if (month == constant23)
            goto INSN_184B23517
        endif

		INSN_184B2331F:
		local2[1] = month
		System.Byte byte = dateTime.Day
		month = byte

		if (byte == constant28)
            goto INSN_184B23371
        endif

		if (byte == constant30)
            goto INSN_184B23537
        endif

		INSN_184B23371:
		local2[2] = month
		ProjectM.WeekDay weekDay = dateTime.WeekDay

		if (weekDay == 0)
            goto INSN_184B233C2
        endif

		if (weekDay == 0)
            goto INSN_184B23557
        endif

		INSN_184B233C2:
		local2[3] = weekDay
		System.Byte dayOfWeek = dateTime.DayOfWeek

		if (dayOfWeek == constant42)
            goto INSN_184B23414
        endif

		if (dayOfWeek == constant44)
            goto INSN_184B23577
        endif

		INSN_184B23414:
		local2[4] = dayOfWeek
		System.Byte hour = dateTime.Hour

		System.String string = .ToString("00") //(String format)

		if (string == 0)
            goto INSN_184B23469
        endif

		if (string == 0)
            goto INSN_184B23597
        endif

		INSN_184B23469:
		local2[5] = string
		System.Byte minute = dateTime.Minute

		System.String string2 = .ToString("00") //(String format)

		if (string2 == 0)
            goto INSN_184B234BE
        endif

		if (string2 == 0)
            goto INSN_184B235B7
        endif

		INSN_184B234BE:
		local2[6] = string2

		System.String string3 = System.String.Format("{0}-{1}-{2} | {3}({4}) {5}:{6}", local2) //(String format, Object[] args)
		return string3
		throw new System.NullReferenceException()

		INSN_184B234F7:

		INSN_184B23517:

		INSN_184B23537:

		INSN_184B23557:

		INSN_184B23577:

		INSN_184B23597:

		INSN_184B235B7:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDateTimeExtensions
	static System.Boolean IsInTimeSpan(ProjectM.GameDateTime& dateTime, ProjectM.DayTimeSpan& timeSpan)

		if (timeSpan.HasValue != False)
		    System.Byte endMonth = timeSpan.EndMonth
		    System.Byte startMonth = timeSpan.StartMonth
		    System.Byte month = dateTime.Month

		    if (startMonth > endMonth)

		        if (month < startMonth)

		            if (month > endMonth)
		                ulong local5 = 0
		                return local5
		            endif
                    

		            if (startMonth > month)
                        goto INSN_184B231CA
                    endif
		        endif
                

		        if (constant2 == 127)
                    goto INSN_184B2317D
                endif
		        ProjectM.WeekDay weekDay = dateTime.WeekDay

		        if (weekDay > 6)
                    goto INSN_184B2317D
                endif
		        dateTime += constant5

		        if (constant2 != 1)
                    goto INSN_184B2317D
                endif
		        ulong local7 = 0
		        return local7

		        if (constant2 != 2)
                    goto INSN_184B2317D
                endif
		        ulong local8 = 0
		        return local8

		        if (constant2 != 4)
                    goto INSN_184B2317D
                endif
		        ulong local9 = 0
		        return local9

		        if (constant2 != 8)
                    goto INSN_184B2317D
                endif
		        ulong local10 = 0
		        return local10

		        if (constant2 != 16)
                    goto INSN_184B2317D
                endif
		        ulong local11 = 0
		        return local11

		        if (constant2 != 32)
                    goto INSN_184B2317D
                endif
		        ulong local12 = 0
		        return local12

		        if (constant2 == 64)
                    goto INSN_184B231CA
                endif

		        INSN_184B2317D:
		        System.Byte endHour = timeSpan.EndHour
		        System.Int64 local14 = endHour * 60
		        System.Byte endMinute = timeSpan.EndMinute
		        local14 += endMinute
		        System.Byte hour = dateTime.Hour
		        System.Int64 local17 = hour * 60
		        System.Byte minute = dateTime.Minute
		        local17 += minute
		        System.Byte startHour = timeSpan.StartHour
		        System.Int64 local20 = startHour * 60

		        if (timeSpan <= local14)
                    goto INSN_184B231C0
                endif

		        if (local17 >= timeSpan)
                    goto INSN_184B231BD
                endif

		        if (local17 > local14)
                    goto INSN_184B231CA
                endif
		    endif
            
		    System.Int64 local22 = 1
		    return local22

		    INSN_184B231C0:

		    if (timeSpan > timeSpan)
                goto INSN_184B231CA
            endif

		    if ( >= timeSpan)
                goto INSN_184B231BD
            endif

		    INSN_184B231CA:
		    ulong local23 = 0
		    return local23
		    local23 += 88
		    local23 += 104
		    local23 += 120



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDateTimeExtensions
	static System.Boolean TimeValueCheck(System.Int32 start, System.Int32 end, System.Int32 currentVal)

		if (start > end)

		    if (currentVal < start)

		        if (currentVal > end)
		            ulong local3 = 0
		            return local3
		        endif
                
		    endif
            
		    return True


