Type: DayTimeSpan


	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpan
	static ProjectM.DayTimeSpan Default()
		il2cppMethodInfo. = local2
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpan
	static ProjectM.DayTimeSpanBlob GetDayNightSpanBlob(ProjectM.DayTimeSpan dts)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		System.Int64 local3 =  * 0x5A0
		System.Int32 monthsPerYear = ProjectM.DayNightCycleExtensions.MonthsPerYear
		System.Int32 local5 = monthsPerYear * local3

		.Add(local2) //(T& value)
		System.Byte endHour = dts.EndHour

		Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> nativeList = ProjectM.DayTimeSpan.SplitByTime()

		ProjectM.DayTimeSpan.MergeTimes()
		System.Byte endHour2 = dts.EndHour
		ulong local14 = 0

		if (constant40 != 127)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.DayTimeSpan/MinMaxValue item = .Item

		        ProjectM.DayTimeSpan/MinMaxValue item2 = .Item

		        if (item < item2)

		            ProjectM.DayTimeSpan/MinMaxValue item3 = .Item

		            if (constant40 > 1)

		                .Add()
		            else
		            endif
                    

		            if (constant40 <= 2)
                        goto INSN_1813D0C16
                    endif

		            .Add()

		            INSN_1813D0C16:

		            if (constant40 <= 4)
                        goto INSN_1813D0C51
                    endif

		            .Add()

		            INSN_1813D0C51:

		            if (constant40 <= 8)
                        goto INSN_1813D0C8C
                    endif

		            .Add()

		            INSN_1813D0C8C:

		            if (constant40 <= 16)
                        goto INSN_1813D0CC7
                    endif

		            .Add()

		            INSN_1813D0CC7:

		            if (constant40 <= 32)
                        goto INSN_1813D0D02
                    endif

		            .Add()

		            INSN_1813D0D02:

		            if (constant40 <= 64)
                        goto INSN_1813D0D3B
                    endif

		            .Add()

		            INSN_1813D0D3B:

		            ProjectM.DayTimeSpan/MinMaxValue item4 = .Item
		        endif
                
		        local2 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    .Dispose()
		endif
        

		ProjectM.DayTimeSpan.MergeTimes()
		System.Byte endHour3 = dts.EndHour
		System.Int64 local23 = endHour3 * 60
		local23 += endHour3
		System.Int64 local24 = constant90 * 60
		local24 += local10

		Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> nativeList2 = ProjectM.DayTimeSpan.SplitByTime()

		ProjectM.DayTimeSpan.MergeTimes()
		System.Int32 3 = 3
		System.Int64 local32 = 0x10000

		..ctor(3, local32) //(Allocator allocator, Int32 chunkSize)

		ProjectM.DayTimeSpanData dayTimeSpanData = .ConstructRoot<ProjectM.DayTimeSpanData>()

		System.Int32 length3 = .Length

		Unity.Entities.BlobBuilderArray`1<ProjectM.DayTimeSpan/MinMaxValue> blobBuilderArray = .Allocate<ProjectM.DayTimeSpan/MinMaxValue>()

		while (local2 < )

		    ProjectM.DayTimeSpan/MinMaxValue item5 = .Item

		    ProjectM.DayTimeSpan/MinMaxValue item6 = .Item
		    item5.MinMinutes = item6
		    local2 += 1
		endwhile
        

		Unity.Entities.BlobAssetReference`1<ProjectM.DayTimeSpanData> blobAssetReference = .CreateBlobAssetReference<ProjectM.DayTimeSpanData>()

		.Dispose()

		.Dispose()

		if (local42 != 0)
            goto INSN_1813D0F8E
        endif
		return blobAssetReference

		INSN_1813D0F8E:



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpan
	static System.Void MergeTimes(Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> mergedTimeSpans)

		System.Int32 length = mergedTimeSpans.Length
		System.Int32 local2 = length - 1

		while (length > 0)

		    ProjectM.DayTimeSpan/MinMaxValue item = mergedTimeSpans.Item
		    local2 = length

		    ProjectM.DayTimeSpan/MinMaxValue item2 = mergedTimeSpans.Item
		     -= item2

		    ProjectM.DayTimeSpan/MinMaxValue item3 = mergedTimeSpans.Item
		    local2 = length

		    ProjectM.DayTimeSpan/MinMaxValue item4 = mergedTimeSpans.Item

		    mergedTimeSpans.set_Item(local2, item3) //(Int32 index, T value)
		    local2 = length

		    mergedTimeSpans.RemoveAt(local2) //(Int32 index)
		endwhile
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpan
	static Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> SplitByWeekDays(Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> timeSpans, ProjectM.TimeSpanWeekDayFlag weekDayFlag, System.Int32 minutesPerDay, System.Int32 minutesPerWeek)
		ulong local5 = 0

		if (minutesPerDay != 127)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    System.Int32 length = weekDayFlag.Length

		    if (length > 0)

		        ProjectM.DayTimeSpan/MinMaxValue item = weekDayFlag.Item

		        ProjectM.DayTimeSpan/MinMaxValue item2 = weekDayFlag.Item

		        if (item < item2)

		            ProjectM.DayTimeSpan/MinMaxValue item3 = weekDayFlag.Item
		            weekDayFlag += item

		            if (minutesPerDay > 1)

		                weekDayFlag.Add(local5) //(T& value)
		            endif
                    

		            if (minutesPerDay <= 2)
                        goto INSN_1813D159E
                    endif

		            weekDayFlag.Add(local5) //(T& value)

		            INSN_1813D159E:

		            if (minutesPerDay <= 4)
                        goto INSN_1813D15C3
                    endif

		            weekDayFlag.Add(local5) //(T& value)

		            INSN_1813D15C3:

		            if (minutesPerDay <= 8)
                        goto INSN_1813D15E8
                    endif

		            weekDayFlag.Add(local5) //(T& value)

		            INSN_1813D15E8:

		            if (minutesPerDay <= 16)
                        goto INSN_1813D160D
                    endif

		            weekDayFlag.Add(local5) //(T& value)

		            INSN_1813D160D:

		            if (minutesPerDay <= 32)
                        goto INSN_1813D1632
                    endif

		            weekDayFlag.Add(local5) //(T& value)

		            INSN_1813D1632:

		            if (minutesPerDay <= 64)
                        goto INSN_1813D1658
                    endif

		            weekDayFlag.Add(local5) //(T& value)

		            INSN_1813D1658:

		            ProjectM.DayTimeSpan/MinMaxValue item4 = weekDayFlag.Item
		        endif
                
		        local5 += 1

		        System.Int32 length2 = weekDayFlag.Length
		    endif
            

		    weekDayFlag.Dispose()
		else
		endif
        
		timeSpans.m_ListData = constant35
		return timeSpans



	Generated Pseudocode:

	Declaring Type: ProjectM.DayTimeSpan
	static Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> SplitByTime(Unity.Collections.NativeList`1<ProjectM.DayTimeSpan/MinMaxValue> timeSpans, System.Int32 minuteValue, System.Int32 start, System.Int32 end, System.Int32 max)
		ulong local5 = 0
		ulong local6 = 0

		if (end == 0)

		    if (constant9 == local5)
                goto INSN_1813D1422
            endif
		endif
        

		if (end == constant9)
            goto INSN_1813D1422
        endif
		System.Int32 local7 = start * end
		 -= end

		..ctor()

		System.Int32 length = minuteValue.Length

		if (length <= 0)
            goto INSN_1813D12B9
        endif

		ProjectM.DayTimeSpan/MinMaxValue item = minuteValue.Item
		end += local7

		ProjectM.DayTimeSpan/MinMaxValue item2 = minuteValue.Item

		if (end >= item2)
            goto INSN_1813D12A0
        endif

		ProjectM.DayTimeSpan/MinMaxValue item3 = minuteValue.Item

		.Add()
		end += start

		ProjectM.DayTimeSpan/MinMaxValue item4 = minuteValue.Item

		INSN_1813D12A0:
		local6 += 1

		System.Int32 length2 = minuteValue.Length

		INSN_1813D12B9:

		minuteValue.Dispose()
		timeSpans.m_ListData = local5
		return timeSpans

		..ctor()
		 -= constant25

		System.Int32 length3 = minuteValue.Length

		if (length3 <= 0)
            goto INSN_1813D1409
        endif

		ProjectM.DayTimeSpan/MinMaxValue item5 = minuteValue.Item
		end += local7

		ProjectM.DayTimeSpan/MinMaxValue item6 = minuteValue.Item

		if (end >= item6)
            goto INSN_1813D13F0
        endif

		ProjectM.DayTimeSpan/MinMaxValue item7 = minuteValue.Item

		.Add()
		end += constant24

		ProjectM.DayTimeSpan/MinMaxValue item8 = minuteValue.Item

		INSN_1813D13F0:
		local6 += 1

		System.Int32 length4 = minuteValue.Length

		INSN_1813D1409:

		minuteValue.Dispose()

		INSN_1813D1422:


